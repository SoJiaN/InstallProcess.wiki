           

## intent跳转启动
* Instrumentation
    * instrumentation会在应用的任何代码被执行前实例化
    * 监控系统与应用的交互
* intent -->startActivity-->startActivityForResult
* startActivity(Intent intent,Bundle options)
    * options 不支持手动构建的定义（there are no supported definitions for building it manually.）
    * 参考android.app.ActivityOptions-- 转场动画（共享元素）的应用就在这里
    * 兼容包 ActivityOptionsCompat
        ```
        startActivity(
            intent, 
            ActivityOptions.makeSceneTransitionAnimation(this,
                firstSharedView,
                "sharedView")
            .toBundle()
        );
        
        ```
* 都是通过instrumentation的startActivity 进行Activity的启动
* ==Activity的attach()方法是何时调用的？？？？==  应该是在ActivityThread 的初始化中
* Activity attach()
    ```
    //进行诸多成员变量的赋值，ex: ActivtyThread，Instrumentation
     final void attach(Context context, ActivityThread aThread,
            Instrumentation instr, IBinder token, int ident,
            Application application, Intent intent, ActivityInfo info,
            CharSequence title, Activity parent, String id,
            NonConfigurationInstances lastNonConfigurationInstances,
            Configuration config, String referrer, IVoiceInteractor voiceInteractor,
            Window window, ActivityConfigCallback activityConfigCallback) {
            
    ```
* 在`Activity`的
    ```
    startActivityForResult(@RequiresPermission Intent intent, int requestCode,@Nullable Bundle            options) {
    
    ```
    方法中调用 `execStartActivity`
    ```
    mInstrumentation.execStartActivity(
            //启动Activity的Context，即当前Activity
            this,
            //mMainThread在attach()函数中被赋值,代表主线程，本身不是Thread类
            mMainThread.getApplicationThread(),
            //IBinder mToken
            mToken,
            //Activity target
            //哪个Activity正在执行启动（因此接收任何结果）；如果该调用不是由Activity生成的，则可能为空。
            this,
            //startActivityForResult传进来的参数
            intent,
            //int
            requestCode,
            //通过startActivityForResult传进来的参数变换得到
            options);
    ```
## 调用 instrumentation 来启动Activity
内部会通过Instrumentation来尝试启动Activity，这是一个跨进程过程

它会调用ams的startActivity方法，当ams校验完Activity的合法性后，会通过ApplicationThread回调到我们的进程，这也是一次跨进程过程，而ApplicationThread就是一个Binder。回调逻辑是在Binder线程池中完成，所以需要通过Handler H将其切回UI线程，第一个消息是LAUNCH_ACTIVITY，它对应着handleLaunchActivity，在这个方法里面完成了Activity的创建和启动。接着，在Activity的onResume中，Activity的内容将开始渲染到Window上面，然后开始绘制直到我们可以看见。
###### instrumentation 在ActivityThread类中被实例化，是一个Application唯一的对象
* `Instrumentation` 插件化 热修复 修改dex包 在mutiDex解决6K方法数时--》在动态加载dex包时需要修改instrutation类
* `Instrumentation` 类的 `execStartActivity()`
    ```
    public class Instrumentation {
    ```
    ```
    public ActivityResult execStartActivity(
            Context who, IBinder contextThread, IBinder token, Activity target,
            Intent intent, int requestCode, Bundle options) {
        // Binder 类，由.aidl文件生成.java文件
        IApplicationThread whoThread = (IApplicationThread) contextThread;
        //为屏幕内容生成引用
        Uri referrer = target != null ? target.onProvideReferrer() : null;
        //在intent中写入调用者信息
        if (referrer != null) {
            intent.putExtra(Intent.EXTRA_REFERRER, referrer);
        }
        //存放watchDog monitor信息的list
        //和监控有关的操作
        if (mActivityMonitors != null) {
            synchronized (mSync) {
                ... ignore some code ...
            }
        }
        
        try {
            //对 intent的操作
            intent.migrateExtraStreamToClipData();
            //Prepare this {@link Intent} to leave an app process.
            intent.prepareToLeaveProcess(who);
            
            int result = ActivityManager.getService()
                .startActivity(whoThread, who.getBasePackageName(), intent,
                        intent.resolveTypeIfNeeded(who.getContentResolver()),
                        token, target != null ? target.mEmbeddedID : null,
                        requestCode, 0, null, options);
            checkStartActivityResult(result, intent);
        } catch (RemoteException e) {
            throw new RuntimeException("Failure from system", e);
        }
        return null;
    }
    ```
    * ActivityManager.getService()
        ```
        // 和SystemServer 进程进行跨进程通信
        public static IActivityManager getService() {
            // 是位于util包下的Singleton<T> 类的get()方法。调用了create()方法
            return IActivityManagerSingleton.get();
        }
        
        private static final Singleton<IActivityManager> IActivityManagerSingleton =
                new Singleton<IActivityManager>() {
                    @Override
                    protected IActivityManager create() {
                        //IActivityManager 是 AIDL interface
                        //获取一个关联了ActivityManagerService 的 Binder对象
                        final IBinder b = ServiceManager.getService(Context.ACTIVITY_SERVICE);
                        //返回一个IActivityManager.Stub.asInterceUI
                        final IActivityManager am = IActivityManager.Stub.asInterface(b);
                        return am;
                    }
                };
        ```
        * IActivityManager.Stub
        ```
        public interface IActivityManager extends Iinterface
        ```
    * ActivityManagerService(IActivityManager的实现类,已经在SystemServer进程中了)
        * 可以find in path >>>> "extends IActivityManager.Stub", 只找到这一个实现类
        
        ```
        //继承IActivityManager.Stub
        public class ActivityManagerService extends IActivityManager.Stub 
                implements Watchdog.Monitor, BatteryStatsImpl.BatteryCallback {
        ```
        ```
        @Override
        public final int startActivity(IApplicationThread caller, String callingPackage,
                Intent intent, String resolvedType, IBinder resultTo, String resultWho, 
                int requestCode,int startFlags, ProfilerInfo profilerInfo, Bundle bOptions) {
                
            return startActivityAsUser(caller, callingPackage, intent, resolvedType, resultTo,
                    resultWho, requestCode, startFlags, profilerInfo, bOptions,
                    UserHandle.getCallingUserId());
        }
        ```
        ```
        @Override
        public final int startActivityAsUser(IApplicationThread caller, String callingPackage,
                Intent intent, String resolvedType, IBinder resultTo, String resultWho, 
                int requestCode,int startFlags, ProfilerInfo profilerInfo, 
                Bundle bOptions, int userId) {
            // 唯一作用是拿到userId
            //UserHandler.
            enforceNotIsolatedCaller("startActivity");
            userId = mUserController.handleIncomingUser(Binder.getCallingPid(),Binder.getCallingUid(),userId, false, ALLOW_FULL_ONLY, "startActivity", null);
                    
            return mActivityStarter.startActivityMayWait(caller, -1, callingPackage, intent,
                    resolvedType, null, null, resultTo, resultWho, requestCode, startFlags,
                    profilerInfo, null, null, bOptions, false, userId, null, null,
                    "startActivityAsUser");
        }
        ```
        ```
        final UserController mUserController;
        
        ```
        ```
        void enforceNotIsolatedCaller(String caller) {
            //UserHandler Representation of a user on the device.
            //根据Uid 得到Appid ,判断是否属于区间[99000,99999]
            if (UserHandle.isIsolated(Binder.getCallingUid())) {
                throw new SecurityException("Isolated process not allowed to call " + caller);
            }
        }
        ```
        
        * ActivityStarter:  决定了intent和flag如何打开Activity和关联task、stack
            ```
            final ActivityStarter mActivityStarter;
            ```
            ```
            class ActivityStarter{
            ```
            ```
            // 代码非常长 200行
            // 准备启动Activity 要用到的相关信息
            final int startActivityMayWait(IApplicationThread caller, int callingUid,
                    String callingPackage, Intent intent, String resolvedType,
                    IVoiceInteractionSession voiceSession, IVoiceInteractor voiceInteractor,
                    IBinder resultTo, String resultWho, int requestCode, int startFlags,
                    ProfilerInfo profilerInfo, WaitResult outResult,
                    Configuration globalConfig, Bundle bOptions, boolean ignoreTargetSecurity, 
                    int userId,IActivityContainer iContainer, TaskRecord inTask, String reason) {
                    
                    // ... ignore some code...                    
                    // Collect information about the target of the Intent.
                    ActivityInfo aInfo = mSupervisor.resolveActivity(intent, 
                                            rInfo, startFlags, profilerInfo);
                    //ActivityManagerService mService;
                    synchronized (mService) {
                        //The stack currently receiving input or launching the next activity.
                        final ActivityStack stack = mSupervisor.mFocusedStack;
                        
                        // 新建ActivityRecord对象
                        final ActivityRecord[] outRecord = new ActivityRecord[1];
                    int res = startActivityLocked(caller, intent, ephemeralIntent, resolvedType,
                            aInfo, rInfo, voiceSession, voiceInteractor,
                            resultTo, resultWho, requestCode, callingPid,
                            callingUid, callingPackage, realCallingPid, realCallingUid, startFlags,
                            options, ignoreTargetSecurity, componentSpecified, outRecord, container,
                            inTask, reason);
                            
                        // ... ignore some code ...
                    }
                }
            }
            ```
            ```
            int startActivityLocked(IApplicationThread caller, Intent intent, 
                                    Intent ephemeralIntent,String resolvedType, 
                                    ActivityInfo aInfo, ResolveInfo rInfo,
                                    IVoiceInteractionSession voiceSession, 
                                    IVoiceInteractor voiceInteractor,
                                    IBinder resultTo, String resultWho, 
                                    int requestCode, int callingPid, 
                                    int callingUid,String callingPackage, 
                                    int realCallingPid, int realCallingUid, int startFlags,
                                    ActivityOptions options,
                                    boolean ignoreTargetSecurity, 
                                    boolean componentSpecified,
                                    ActivityRecord[] outActivity,
                                    ActivityStackSupervisor.ActivityContainer container,
                                    TaskRecord inTask, String reason) {

                //  ... ignore some code ...
                
                //startActivity
                mLastStartActivityResult = startActivity(caller, intent, 
                                        ephemeralIntent, resolvedType,aInfo, rInfo, 
                                        voiceSession, voiceInteractor, resultTo,
                                        resultWho, requestCode,callingPid, callingUid, 
                                        callingPackage, realCallingPid, realCallingUid, 
                                        startFlags,options, ignoreTargetSecurity, 
                                        componentSpecified, mLastStartActivityRecord,
                                        container, inTask);
                
                return mLastStartActivityResult;
            }
            ```
            ```
            //do not call this method directly. Use {#startActivityLocked } instead.
            private int startActivity(IApplicationThread caller, Intent intent, 
                Intent ephemeralIntent,String resolvedType, ActivityInfo aInfo, ResolveInfo rInfo,
                IVoiceInteractionSession voiceSession, IVoiceInteractor voiceInteractor,
                IBinder resultTo, String resultWho, int requestCode, int callingPid,
                int callingUid,String callingPackage, int realCallingPid, 
                int realCallingUid, int startFlags,ActivityOptions options, 
                boolean ignoreTargetSecurity, boolean componentSpecified,
                ActivityRecord[] outActivity, TaskRecord inTask){
                
                //新建ActivityRecord
                 ActivityRecord r = new ActivityRecord(mService, callerApp, 
                            callingPid, callingUid,callingPackage, intent, resolvedType,
                            aInfo, mService.getGlobalConfiguration(),resultRecord, resultWho,
                            requestCode, componentSpecified, voiceSession != null,
                            mSupervisor, options, sourceRecord);
                if (outActivity != null) {
                    outActivity[0] = r;
                }
                
                return startActivity(r, sourceRecord, voiceSession, voiceInteractor,
                                startFlags,true,options, inTask, outActivity);
            }
            ```
            ```
            // 300--574 比较长的方法   995
            private int startActivity(final ActivityRecord r, ActivityRecord sourceRecord,
                    IVoiceInteractionSession voiceSession, IVoiceInteractor voiceInteractor,
                    int startFlags, boolean doResume, ActivityOptions options, TaskRecord inTask,
                    ActivityRecord[] outActivity) {
                    
                    // ... ignore some code ...
                    
                    // 启动Activity 
                    result = startActivityUnchecked(r, sourceRecord, voiceSession, voiceInteractor,
                            startFlags, doResume, options, inTask, outActivity);

                return result;
            }
            ```
            ```
            private final ActivityStackSupervisor mSupervisor;
            
            // Note: This method should only be called from {@link startActivity()}.
            private int startActivityUnchecked(final ActivityRecord r, ActivityRecord sourceRecord,
                    IVoiceInteractionSession voiceSession, IVoiceInteractor voiceInteractor,
                    int startFlags, boolean doResume, ActivityOptions options, TaskRecord inTask,
                    ActivityRecord[] outActivity) {
                        //如果目标堆栈先前不可得到焦点（之前的堆栈顶部运行活动不可见），
                        //则之前任何将堆栈移动到该堆栈的调用都不会更新焦点堆栈。
                        //如果现在开始新的活动允许任务堆栈可以聚焦，那么确保我们现在相应地更新聚焦的堆栈。
                        mSupervisor.resumeFocusedStackTopActivityLocked(
                                            mTargetStack,mStartActivity,mOptions);
            }
            ```
    * ActivityStackSupervisor.resumeFocusedStackTopActivityLocked 方法
        ```
        boolean resumeFocusedStackTopActivityLocked(ActivityStack targetStack, 
            ActivityRecord target, ActivityOptions targetOptions) {
            
                // ... ignore some code ...
                if (targetStack != null && isFocusedStack(targetStack)) {
                    return targetStack.resumeTopActivityUncheckedLocked(target, targetOptions);
                }
        
                return false;
        }
        ```
    * ActivityStack 
        ```
        /**
         * State and management of a single stack of activities.
         */
        class ActivityStack<T extends StackWindowController> extends onfigurationContainer
                implements StackWindowListener {
        ```
        ```
        // 确保堆栈中的顶层Activity已经被onresume()了
         boolean resumeTopActivityUncheckedLocked(ActivityRecord prev, ActivityOptions options) {

                // ... ignore some code ...
                result = resumeTopActivityInnerLocked(prev, options);
                return result;
        }
        ```
        ```
        // 非常长的 方法
        private boolean resumeTopActivityInnerLocked(ActivityRecord prev,ActivityOptions options){
                //  ... ignore some code ...
                mStackSupervisor.startSpecificActivityLocked(next, true, true);
        }
        ```
    * 绕回到了ActivityStackSupervisor 类 
        * startSpecificActivityLocked 方法
            ```
            void startSpecificActivityLocked(ActivityRecord r,boolean andResume, boolean checkConfig) {
            
                if (app != null && app.thread != null) {
                    try {
                        realStartActivityLocked(r, app, andResume, checkConfig);
                        return;
                    }
                    //  ... ignore some code ...
                }
                
                // 先fork新进程，然后通过反射和ipc调用ActivityThread的bindApplication实例化
                
                // 在 ActivityManagerService 的进程里调用Process.java 的 start 方法。
                // 通知zygote 进程fork 新进程，初始化完成后通过反射调用ActivityThread 的main方法
                // 在main方法里调用 attach 方法 通过ActivtyManagerService 这个binder 调用到
                // ActivityManagerService 的 attchApplication 方法(书签V),
                // 调用attachApplicationLocked 方法，通过IPC（AMS）调回 ActivityThread 
                // 的 bindApplication 方法，进行当前App进程的Instumentation的实例化（书签6,7）
                mService.startProcessLocked(r.processName, r.info.applicationInfo, true, 0,
                                        "activity", r.intent.getComponent(), false, false, true);
            }
            ```
        * realStartActivityLocked 方法
            ```
            final boolean realStartActivityLocked(ActivityRecord r,
                ProcessRecord app,boolean andResume, boolean checkConfig) throws RemoteException {
            
                //  ... ignore some code ...
                
                // app 是 ProcessRecord 对象
                app.thread.scheduleLaunchActivity(new Intent(r.intent), r.appToken,
                        System.identityHashCode(r), r.info,
                        // TODO: Have this take the merged configuration instead of separate global and
                        // override configs.
                        mergedConfiguration.getGlobalConfiguration(),
                        mergedConfiguration.getOverrideConfiguration(), r.compat,
                        r.launchedFromPackage, task.voiceInteractor, app.repProcState, r.icicle,
                        r.persistentState, results, newIntents, !andResume,
                        mService.isNextTransitionForward(), profilerInfo);
            }
            ```
            * 查看ProcessRecord的thread 
            ```
                // the actual proc...  may be null only if
                // 'persistent' is true (in which case we
                // are in the process of launching the app)
                IApplicationThread thread; 
            ```
            
            * IApplicationThread 是一个Binder类
            * IApplicationThread 的实现类 `ApplicationThread` , 是 `ActivityThread`的内部类
            * ActivityThread 在SystemService中被初始化，ApplicationThread 在ActivityThread 的构造方法中被初始化
                ```
                public interface IApplicationThread extends IInterface {
                ```

                ```
                private class ApplicationThread extends IApplicationThread.Stub {
                ```

                ```
                // we use token to identify this activity without having to send the
                // activity itself back to the activity manager. (matters more with ipc)
                // 从这里转换到我们自己的应用进程中来了
                @Override
                public final void scheduleLaunchActivity(Intent intent, IBinder token, int ident,
                        ActivityInfo info, Configuration curConfig, Configuration overrideConfig,
                        CompatibilityInfo compatInfo, String referrer, 
                        IVoiceInteractor voiceInteractor,int procState, 
                        Bundle state,PersistableBundle persistentState,
                        List<ResultInfo> pendingResults,                                
                        List<ReferrerIntent> pendingNewIntents,boolean notResumed,
                        boolean isForward, ProfilerInfo profilerInfo) {
                                updateProcessState(procState, false);
                                ActivityClientRecord r = new ActivityClientRecord();
                                r.token = token;
                                r.ident = ident;
                                r.intent = intent;
                                r.referrer = referrer;
                                r.voiceInteractor = voiceInteractor;
                                r.activityInfo = info;
                                r.compatInfo = compatInfo;
                                r.state = state;
                                r.persistentState = persistentState;
                                r.pendingResults = pendingResults;
                                r.pendingIntents = pendingNewIntents;
                                r.startsNotResumed = notResumed;
                                r.isForward = isForward;
                                r.profilerInfo = profilerInfo;
                                r.overrideConfig = overrideConfig;
                                updatePendingConfiguration(curConfig);
                                sendMessage(H.LAUNCH_ACTIVITY, r);
                }
                ```
                * `sendMessage(H.LAUNCH_ACTIVITY,r)`
                    * Handler H 控制整个Activity的接受消息机制
                    * 通过SystemServer--ActivityManagerService--其他线程发送消息给主线程
                    * 通过H.handleMessage 来处理消息，在H类中定义了50种消息
                    
                    ```
                    private class H extends Handler {
                    ```
                    ```
                    public void handleMessage(Message msg) {
                        if (DEBUG_MESSAGES) Slog.v(TAG, ">>> handling: " + codeToString(msg.what));
                        switch (msg.what) {
                            case LAUNCH_ACTIVITY: {
                                final ActivityClientRecord r = (ActivityClientRecord) msg.obj;
                                //返回了一个LoadedApk.java 类的对象
                                //LoadedApk对象是APK文件在内存中的表示。
                                //Apk文件的相关信息，诸如Apk文件的代码和资源，甚至代码里面的Activity，Service等组件的信息我们都可以通过此对象获取。
                                r.loadedApk = getLoadedApkNoCheck(
                                        r.activityInfo.applicationInfo, r.compatInfo);
                                handleLaunchActivity(r, null, "LAUNCH_ACTIVITY");
                                // ignore some code...
                        } break;
                        // ...
                    }
                    ```
                    ```
                    private void handleLaunchActivity(ActivityClientRecord r, Intent customIntent, String reason) {
                        //  ... ignore some code ...
                        try{
                            WindowManagerGlobal.initialize();
                            Activity a = performLaunchActivity(r, customIntent);
                        }catch(){
                            // If there was an error, for any reason, tell the activity manager to stop us.
                        }
                    	//	... ignore some code ...
                    }
                    ```
                    ```
                    private Activity performLaunchActivity(ActivityClientRecord r, Intent customIntent) {
                          // ... ignore some code ...
                          
                          //1. 从ActivtyClientRecord 里获取要启动的 Activity 的组件信息
                          ActivityInfo aInfo = r.activityInfo;
                          if (r.loadedApk == null) {
                              r.loadedApk = getLoadedApk(aInfo.applicationInfo, r.compatInfo,
                                      Context.CONTEXT_INCLUDE_CODE);
                          }
                          ComponentName component = r.intent.getComponent();
                          if (component == null) {
                              component = r.intent.resolveActivity(
                                      mInitialApplication.getPackageManager());
                              r.intent.setComponent(component);
                          }
                          if (r.activityInfo.targetActivity != null) {
                              component = new ComponentName(r.activityInfo.packageName,
                                      r.activityInfo.targetActivity);
                          }
                          // 创建 ContextImpl,通过 Instrumentation.new Activity 方法使用 ClassLoader创建Activity对象
                          ContextImpl appContext = createBaseContextForActivity(r);
                          Activity activity = null;
                          try {
                              java.lang.ClassLoader cl = appContext.getClassLoader();
                              activity = mInstrumentation.newActivity(
                                      cl, component.getClassName(), r.intent);
                              StrictMode.incrementExpectedActivityCount(activity.getClass());
                              r.intent.setExtrasClassLoader(cl);
                              r.intent.prepareToEnterProcess();
                              if (r.state != null) {
                                  r.state.setClassLoader(cl);
                              }
                          } catch (Exception e) {
                              if (!mInstrumentation.onException(activity, e)) {
                                  throw new RuntimeException(
                                          "Unable to instantiate activity " + component
                                                  + ": " + e.toString(), e);
                              }
                          }
                          // 3.创建 Application 对象
                          try {
                              Application app = r.loadedApk.makeApplication(false, mInstrumentation);
                              if (localLOGV) Slog.v(TAG, "Performing launch of " + r);
                              if (localLOGV) Slog.v(
                                      TAG, r + ": app=" + app
                                              + ", appName=" + app.getPackageName()
                                              + ", pkg=" + r.loadedApk.getPackageName()
                                              + ", comp=" + r.intent.getComponent().toShortString()
                                              + ", dir=" + r.loadedApk.getAppDir());
                              // 4. attach context/window 等，初始化数据
                              if (activity != null) {
                                  CharSequence title = r.activityInfo.loadLabel(appContext.getPackageManager());
                                  Configuration config = new Configuration(mCompatConfiguration);
                                  if (r.overrideConfig != null) {
                                      config.updateFrom(r.overrideConfig);
                                  }
                                  if (DEBUG_CONFIGURATION) Slog.v(TAG, "Launching activity "
                                          + r.activityInfo.name + " with config " + config);
                                  Window window = null;
                                  if (r.mPendingRemoveWindow != null && r.mPreserveWindow) {
                                      window = r.mPendingRemoveWindow;
                                      r.mPendingRemoveWindow = null;
                                      r.mPendingRemoveWindowManager = null;
                                  }
                                  appContext.setOuterContext(activity);
                                  activity.attach(appContext, this, getInstrumentation(), r.token,
                                          r.ident, app, r.intent, r.activityInfo, title, r.parent,
                                          r.embeddedID, r.lastNonConfigurationInstances, config,
                                          r.referrer, r.voiceInteractor, window, r.configCallback);
                                  if (customIntent != null) {
                                      activity.mIntent = customIntent;
                                  }
                                  r.lastNonConfigurationInstances = null;
                                  checkAndBlockForNetworkAccess();
                                  activity.mStartedActivity = false;
                                  int theme = r.activityInfo.getThemeResource();
                                  if (theme != 0) {
                                      activity.setTheme(theme);
                                  }
                                  // 5.回调主线程的 oncreate()
                                  activity.mCalled = false;
                                  if (r.isPersistable()) {
                                      mInstrumentation.callActivityOnCreate(activity, r.state, r.persistentState);
                                  } else {
                                      mInstrumentation.callActivityOnCreate(activity, r.state);
                                  }
                                  if (!activity.mCalled) {
                                      throw new SuperNotCalledException(
                                              "Activity " + r.intent.getComponent().toShortString() +
                                                      " did not call through to super.onCreate()");
                                  }
                                  r.activity = activity;
                                  r.stopped = true;
                                  if (!r.activity.mFinished) {
                                      activity.performStart();
                                      r.stopped = false;
                                  }
                                  if (!r.activity.mFinished) {
                                      if (r.isPersistable()) {
                                          if (r.state != null || r.persistentState != null) {
                                              mInstrumentation.callActivityOnRestoreInstanceState(activity, r.state,
                                                      r.persistentState);
                                          }
                                      } else if (r.state != null) {
                                          mInstrumentation.callActivityOnRestoreInstanceState(activity, r.state);
                                      }
                                  }
                                  if (!r.activity.mFinished) {
                                      activity.mCalled = false;
                                      if (r.isPersistable()) {
                                          mInstrumentation.callActivityOnPostCreate(activity, r.state,
                                                  r.persistentState);
                                      } else {
                                          mInstrumentation.callActivityOnPostCreate(activity, r.state);
                                      }
                                      if (!activity.mCalled) {
                                          throw new SuperNotCalledException(
                                                  "Activity " + r.intent.getComponent().toShortString() +
                                                          " did not call through to super.onPostCreate()");
                                      }
                                  }
                              }
                              r.paused = true;
                              mActivities.put(r.token, r);
                          } catch (SuperNotCalledException e) {
                              throw e;
                          } catch (Exception e) {
                              if (!mInstrumentation.onException(activity, e)) {
                                  throw new RuntimeException(
                                          "Unable to start activity " + component
                                                  + ": " + e.toString(), e);
                              }
                          }
                          return activity;
                      }
                    ```
* ActivityThread.java
```
public final class ActivityThread {
    //创建ApplicationThread对象
    final ApplicationThread mAppThread = new ApplicationThread();
    final Looper mLooper = Looper.myLooper();
    final H mH = new H();
    //当前进程中首次初始化的app对象
    Application mInitialApplication;
    final ArrayList<Application> mAllApplications;
    //标记当前进程是否为system进程
    boolean mSystemThread = false;
    //记录system进程的ContextImpl对象
    private ContextImpl mSystemContext;
}
```
* 创建ApplicationThread对象 ，初始化Application对象
    * 其中mInitialApplication的赋值过程分两种场景:
        * system_server进程是由ActivityThread.attach()过程赋值; (传值为false.会默认绑定到AWS)
        * 普通app进程是由是由ActivityThread.handleBindApplication()过程赋值;这是进程刚创建后attach到system_server后, 便会binder call到app进程来执行该方法.
        * 

----------

* mParent为当前Activity的父Activity
* ActivityGroup类是Activity类的子类，在API 13 被弃用，TabActivity是ActivityGroup 的唯一子类
* Instrumentation.java的 execStartActivity方法
    * 将contextweThread 转换为IApplicationThread 
    * 通过AddMonitor(Instumentation.Activity.ActivityMonitor)方法添加特定种类Intent的监控信息
    * ActivityThread 代表了Application的主线程，UI线程，是一个普通类
        * 执行main函数
    * 
* 四大组件通过ApplicationThread 接受服务端消息
* IApplicationThread 是AIDL 文件。
* ApplicationThread extends IApplicationThread.Stub
* 
## FrameWork 启动流程
* ![FrameWork 启动流程][1]

  [1]: https://hawksjamesf.github.io/blog/asset/2018-03-15/2018-03-15-launch-activity-2.png