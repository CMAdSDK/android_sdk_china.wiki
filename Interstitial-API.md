# Interstitial Ad API
对于base包sdk以及ext包sdk banner 样式广告的api是一致的
* **com.cmcm.adsdk.interstitial.InterstitialAdManager**

	方法名 | 方法解释
	------- | -------
	loadAd() | 插屏广告加载
	showAd() | 插屏广告展示
	setInterstitialCallBack(InterstitialAdCallBack listener) | 设置插屏广告请求回调
	setInterstialOverClickEnable(boolean enable) | 设置插屏广告阴影部分是否可点击
	
* **com.cmcm.adsdk.interstitial.InterstitialAdCallBack**

	方法名 | 方法解释
	--------------- |   -----------------
		onAdLoaded( )	 | 插屏广告请求成功                      
	onAdLoadFailed( ) | 插屏广告请求失败
	onAdClicked( ) | 点击插屏广告
	onAdDisplayed( ) | 隐藏插屏广告
	onAdDismissed(int errorcode)	 | 关闭插屏广告


