# Native Ad api
基础包sdk中Native Ad的api与扩展包中的有少许的不同

####基础包sdk api
对于sdk基础包对外暴露的API :
* **com.cmcm.adsdk.nativead.NativeAdManagerMini** 

	方法名 | 方法解释
	------- | -------
	NativeAdManagerMini(Context context, String posid) | NativeAdManagerMini 构造函数
	setNativeAdListener(INativeAdLoaderListener listener)| native广告请求的回调接口
	loadAd( )| 并发请求
	preloadAd( )| 顺序请求
	getAd( )| 获取广告对象
	
* **com.cmcm.baseapi.ads.INativeAd**

	方法名 | 方法解释
	------- | -------
	getAdtitle() | 标题
	getAdBody() | 描述
	getAdIconUrl() | 图标链接
	getAdCoverImageUrl() | 背景图片链接
	getAdCallToAction() | 按钮文字
	getAdStarRating() | 返回评分条的值
	getAdSocialContext() | 广告的下载量或网址等小标题信息
        getExtPics() | 三图样式中三图的uri
	hasExpired() | 检测广告是否过去
	isDownLoadApp() | 该app是否是下载类型 (true: 是 false: 否 null: 无app信息
	setImpressionListener(ImpressionListener listener) | 设置广告展示上报
	registerViewForInteraction(View view) | 注册广告view
	unregisterView() | 取消注册

* **com.cmcm.baseapi.ads.INativeAdLoaderListener**

	方法名 | 方法解释
	------- | -------
	onAdLoaded() | 广告加载成功回调
	adFailedToLoad(int error) | 广告加载失败回调
	adClicked(INativeAd ad) | 广告被点击的回调

####扩展包sdk api
对于sdk扩展包对外暴露的API :
* **com.cmcm.adsdk.nativead.NativeAdManagerEx** 

	方法名 | 方法解释
	------- | -------
	NativeAdManagerEx(Context context, String posid) | NativaAdManagerEx 构造函数
	setNativeAdListener(INativeAdLoaderListener listener)| native广告请求的回调接口
	loadAd( )| 并发请求
	getAd( )| 获取广告对象
	
* **com.cmcm.baseapi.ads.INativeAd**

	方法名 | 方法解释
	------- | -------
	getAdtitle() | 标题
	getAdBody() | 描述
	getAdIconUrl() | 图标链接
	getAdCoverImageUrl() | 背景图片链接
	getAdCallToAction() | 按钮文字
	getAdStarRating() | 返回评分条的值
	getAdSocialContext() | 广告的下载量或网址等小标题信息
        getExtPics() | 三图样式中三图的uri
	hasExpired() | 检测广告是否过去
	isDownLoadApp() | 该app是否是下载类型 (true: 是 false: 否 null: 无app信息
	setImpressionListener(ImpressionListener listener) | 设置广告展示上报
	registerViewForInteraction(View view) | 注册广告view
	unregisterView() | 取消注册

* **com.cmcm.baseapi.ads.INativeAdLoaderListener**

	方法名 | 方法解释
	------- | -------
	onAdLoaded() | 广告加载成功回调
	adFailedToLoad(int error) | 广告加载失败回调
	adClicked(INativeAd ad) | 广告被点击的回调