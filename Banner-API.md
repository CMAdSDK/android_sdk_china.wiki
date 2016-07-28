# Banner Ad API
对于base包sdk以及ext包sdk banner 样式广告的api是一致的

* **com.cmcm.adsdk.banner.CMNativeBannerView**

	方法名 | 方法解释
	------- | -------
	setPosid(String adUnitId) | 设置adUnitId
	setAdSize(CMBannerSize size) |设置banner广告样式
	setAdListener(CMBannerAdListener listener) | 设置banner广告请求回调接口
	loadAd() | 加载banner广告
	prepare() | 加载成功之后调用该方法展示banner样式广告

	
	
* 	**com.cmcm.adsdk.banner.CMBannerAdListener**

	方法名 | 方法解释
	------- | -------
	onAdLoaded(CMAdView view) | banner广告请求成功
	adFailedToLoad(CMAdView view, int error) | banner广告请求失败
	onAdClicked(CMAdView view) | 点击banner广告

* **com.cmcm.adsdk.banner.CMBannerAdSize**

	参数 | 参数描述
	------- | -------
	CMBannerAdSize.BANNER_320_50 | banner 320 * 50 样式         
	CMBannerAdSize.BANNER_300_250 | banner 320 * 250 样式
