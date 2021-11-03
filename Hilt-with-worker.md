https://developer.android.com/topic/libraries/architecture/workmanager/advanced/custom-configuration#remove-default

remove the default initializer
To provide your own configuration, you must first remove the default initializer. To do so, update AndroidManifest.xml using the merge rule tools:node="remove".

Since WorkManager 2.6, App Startup is used internally within WorkManager. To provide a custom initializer you need to remove the androidx.startup node.

If you don't use App Startup in your app, you can remove it completely.


 <!-- If you want to disable android.startup completely. -->
 <provider
    android:name="androidx.startup.InitializationProvider"
    android:authorities="${applicationId}.androidx-startup"
    tools:node="remove">
 </provider>

custom 한 construct 를 위해 default 초기화를 위와 같이 지운다. 2.6 이전에는 지우는 방법이 다름 위방법은 2.6 부터 제공되는 방법



=====
kapt 'androidx.hilt:hilt-compiler:1.0.0' 가 없으면 inject 로 worker 만들떄 
java.lang.NoSuchMethodException: com.visk.android.stockmanager.worker.StockRefreshWorker.<init> [class android.content.Context, class androidx.work.WorkerParameters]
이와 같은 에러가 날 수 있다.