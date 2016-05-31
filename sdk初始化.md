## SDK 初始化
在使用天马sdk请求广告之前，首先要对天马SDK进行初始化，初始化的位置是在项目Application的onCreate（）方法中:
```java
/**
 * 
 * 在Application的onCreate（）方法中初始化天马SDK
 */
public class MyApplication extends Application {

	@Override
	public void onCreate() {
        super.onCreate();
        //init sdk
        //The first parameter：Context
        //The second parameter: Mid(the identifier of the app，the first four numbers of posid)
        //The third parameter：product channel id（can be null）
        CMAdManager.applicationInit(Context, Your Mid, "");

        //if you want to print debug log ,set it
        //CMAdManager.enableLog();
    }
}
```
## Updating your AndroidManifest.xml

更新Application在AndroidManifest.xml中name:

```xml
  <application
        android:allowBackup="true"
        android:name="com.cmcm.ads.MyApplication" //更新 application name
        android:icon="@drawable/ic_launcher"
        android:label="@string/app_name"
        android:theme="@style/AppTheme" >
        <activity android:name=".MainActivity">
        ...
        ...
   </application>
```