# Interstitial Ad 广告样式

插屏广告提供全屏体验，通常通过合并富媒体互动提供了比横幅广告更好的展示效果。插屏广告一般在你的app自然过渡过程展示，例如在完成一次游戏关卡或在等待一个新的视图加载时你可以使用InterstitialAdManager对象及其相关回调函数在您的应用程序中展示插屏广告。

# 准备工作
在接入插屏广告之前，你需要通过 [Getting Started Guide](https://github.com/CMAdSDK/android_sdk/wiki/Getting-Started) 去接入天马sdk到你的项目中去。

#Demo以及获取插屏广告步骤

**Demo:**

简单Demo示例, 点击 [the CMAdSDK-sample](https://github.com/CMAdSDK/android_sdk_china.git).

**获取插屏广告步骤:**

1.Create InterstitialAdManager and set posid

2.Set callback interface which is InterstitialAdCallBack

3.Load interstitial Ad

4.Display interstitial Ad 

#app中加载插屏广告
###检查 AndroidManifest.xml file
确定AndroidManifest.xml文件中是否有该权限:

```xml
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
```


###代码示例
###1.创建 InterstitialAdManager and set posid 
###2.Set callback interface which is InterstitialAdCallBack

		
```java
     if(interstitialAdManager == null) {
			//step1 : create interstitialAdManager
			//The first parameter：Context
			//The second parameter: posid
			interstitialAdManager = new InterstitialAdManager(this, posid);
		}
		//step2 : set callBack listener if you need .
		interstitialAdManager
				.setInterstitialCallBack(new InterstitialAdCallBack() {
					@Override
					public void onAdLoadFailed(int errorCode) {
					
					}

					@Override
					public void onAdLoaded() {
						isAdReady = true;
					}

					@Override
					public void onAdClicked() {
						//ad clicked
					}

					@Override
					public void onAdDisplayed() {
						//ad display
					}

					@Override
					public void onAdDismissed() {
						//click close button that ad destory
					}
				});
		isAdReady = false;
	
```
###3.加载 interstitial Ad

```java
	//step3 : start load interstitialAd by InterstitialAdManager#loadAd()
	interstitialAdManager.loadAd();
```
###4.展示 interstitial Ad 	

```java
        //step4 : if load interstitialAd success ,
		//you can show Ad by InterstitialAdManager#showAd()
		if(interstitialAdManager != null && isAdReady) {
			interstitialAdManager.showAd();
		}
```

插屏Demo示例 CMAdSdkDemo/src/main/java/com/cmcm/ads/InterstitalAdSampleActivity.java
