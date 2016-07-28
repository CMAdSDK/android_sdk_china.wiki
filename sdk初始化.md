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
        //The second parameter: AppId(the identifier of the app，the first four numbers of AdUnitId)
        //The third parameter：product channel id（can be null）
        CMAdManager.applicationInit(Context, Your AppId, "");

        //if you want to print debug log ,set it
        //CMAdManager.enableLog();
		//如果接入插屏以及banner广告样式 你需要设置以下接口：
 		 /**
         * 	参数 MyImageLoadListener 
         * 	如果你本地有图片加载模块，则该参数为你的图片加载模块；
         * 	如果你本地没有图片加载模块，则参考CMAdSDKDemo 中MyApplication设置该图片加载模块
         *  
         */
         // CMAdManagerFactory.setImageDownloadListener(new MyImageLoadListener());
    }
}
```
