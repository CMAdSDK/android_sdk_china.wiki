# Banner Ad 广告样式
Banner广告通常展示在应用程序的顶部或者底部，通过天马sdk将banner广告添加到你的应用程序中只需要仅仅的几行代码。
# 准备工作
在接入Banner广告之前，你需要通过 [新手入门](https://github.com/CMAdSDK/android_sdk_china/wiki/%E5%85%A5%E9%97%A8) 去接入天马sdk到你的项目中去。
#Demo以及获取Banner广告步骤

**Simple:**

简单simple示例, 点击 [示例](https://github.com/CMAdSDK/android_sdk_china/tree/master/pegasi_simple).

**获取Banner广告步骤:**

1.Define a Layout XML for your banner ad.

2.Create CMNativeBannerView and set the size of banner or posId of banner

3.set callback interface which is CMBannerAdListener

4.load banner ad and display banner ad

5.if the acitivity destory , suggest destory the banner view

#app中加载Banner广告
###检查 AndroidManifest.xml file
确定AndroidManifest.xml文件中是否有该权限

```xml
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
```
###代码示例
###1.定义 Layout XML for your banner ad.
**note:** Activity布局文件中定义一个布局容器,该容器可以是 FrameLayout , LinearLayout etc.
res/layout/native_ad_layout.xml

```xml
<FrameLayout
     android:id="@+id/origin_picks"
     ...
        />
```
###2.创建 CMNativeBannerView and 设置 the size of banner or adUnitId of banner
```java
CMNativeBannerView bannerView = new CMNativeBannerView(Context);
bannerView.setAdSize(CMBannerAdSize);
bannerView.setPosid(adUnitId);
```
**Note:** 当前banner样式广告size只支持两种分别是 *CMBannerAdSize.BANNER_300_250* or *CMBannerAdSize.BANNER_320_50*

###3.设置banner广告请求的回调

```java
bannerView.setAdListener(new CMBannerAdListener() {
    @Override
     public void onAdLoaded(CMAdView adView) {
			//load success , do other operator
     }

    @Override
    public void adFailedToLoad(CMAdView adView, int errorCode) {
     	   //load failed
    }

    @Override
    public void onAdClicked(CMAdView adView) {

    }
});
```
###4.加载并展示banner
加载: 

```java
bannerView.loadAd();
```
展示：

```java
public void onAdLoaded(CMAdView ad) {
     mLayoutContainer.removeAllViews();
     mLayoutContainer.addView(ad);
 }
```
### 5.销毁bannerVeiw

```java
@Override
protected void onDestroy() {
    super.onDestroy();
    if(cmNativeBannerView != null){
        cmNativeBannerView.onDestroy();
    }
}
```
