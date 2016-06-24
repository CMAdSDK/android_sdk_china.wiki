# 原生广告样式
原生广告不仅可以让你的应用程序轻松变现而且很容易与你的app相融合。
# 准备工作
在接入Native广告之前，你需要通过 [新手入门](https://github.com/CMAdSDK/android_sdk_china/wiki/%E5%85%A5%E9%97%A8) 去接入天马sdk到你的项目中去。
#Demo以及获取Native广告步骤

**Demo:**

简单Demo示例, 点击 [示例](https://github.com/CMAdSDK/android_sdk_china.git).

**获取Native广告步骤:**

1.Create NativeAdManager and set posid or INativeAdLoaderListener

2.Load Native Ad

3.Custom a layout for display Native Ad 

4.Add the NativeAd View to the nativeAdContainer and display Native Ad


#app中加载Native广告
###检查 AndroidManifest.xml file
确定AndroidManifest.xml文件中是否有该权限

```xml
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
```


***如果接入了百度广告:***

```xml
<!--for 百度 -->
	<uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<!--for 百度-->
```
***添加meta以及activity:***

```xml
<meta-data  android:name="BaiduMobAd_APP_ID" android:value="You Baidu AppId" />
     <activity
          android:name="com.baidu.mobad.feeds.BaiduActivity"
          android:configChanges="keyboard|keyboardHidden|orientation" />
```

***如果接入了广点通广告:***

```xml
<!--for 广点通 -->
	<uses-permission android:name="android.permission.INTERNET" />    
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE"/>
    <uses-permission android:name="android.permission.READ_PHONE_STATE"/>
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />  
    <uses-permission android:name="android.permission.ACCESS_COARSE_UPDATES"/>
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
<!--for 广点通-->
```
***添加service以及activity:***

```xml
<service android:name="com.qq.e.comm.DownloadService" android:exported="false" />
  <activity android:name="com.qq.e.ads.ADActivity" android:theme="@android:style/Theme.Translucent" />
```
###1.创建 NativeAdManager and set posid or INativeAdLoaderListener
####1.1  基础包

```java
		//setp1 : create nativeAdManagerMini
        //The first parameter：Context
        //The second parameter: posid
        nativeAdManagerMini = new NativeAdManagerMini(this, mAdPosid);

        //setp2 : set callback listener(INativeAdLoaderListener)
        nativeAdManagerMini.setNativeAdListener(new INativeAdLoaderListener() {
            @Override
            public void adLoaded() {
              //load success
            }

            @Override
            public void adFailedToLoad(int i) {
              //load failed
            }

            @Override
            public void adClicked(INativeAd iNativeAd) {
               //ad click
            }
        });
```
####1.2  扩展包

```java
        //setp1 : create nativeAdManagerEx
        //The first parameter：Context
        //The second parameter: posid
        nativeAdManagerEx = new NativeAdManagerEx(this, mAdPosid);

        //setp2 : set callback listener(INativeAdLoaderListener)
        nativeAdManagerEx.setNativeAdListener(new INativeAdLoaderListener() {
            @Override
            public void adLoaded() {
                //ad load  success ,you can do other something here
            }

            @Override
            public void adFailedToLoad(int i) {
                //load failed
            }

            @Override
            public void adClicked(INativeAd iNativeAd) {
               //ad clicked
            }
        });
```
###2.加载 Native Ad
####2.1  SDK Base Version
```java
  nativeAdManagerMini.loadAd();
```
####2.2  SDK Ext Version
```java
  nativeAdManagerEx.loadAd();
```
###3.自定义布局展示Native 样式广告 
自定义展示native 广告样式布局  

```xml
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:orientation="vertical"
    android:background="@drawable/ad_border"
    android:layout_height="wrap_content" >
    <RelativeLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_alignParentBottom="true"
        android:padding="10dp" >
             <ImageView
                 android:id="@+id/big_iv_icon"
                ...
                />
            <TextView
                android:id="@+id/big_main_title"
                ...
                />

            <TextView
                android:id="@+id/big_sub_title"
                ...
                />

            <Button
                android:id="@+id/big_btn_install"
                ...
                />
    </RelativeLayout>
</LinearLayout>

如果接入了三图广告，则需要添加新建一个三图广告样式布局
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:orientation="vertical"
    android:background="@drawable/ad_border"
    android:layout_height="wrap_content" >
    
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content">
        <ImageView
            android:id="@+id/iv_pic1"
           ...
            />

        <ImageView
            android:id="@+id/iv_pic2"
           ...
            />

        <ImageView
            android:id="@+id/iv_pic3"
           ...
            />
    </LinearLayout>

</LinearLayout>
```
初始化广告数据并在布局中填充数据,
```java
            //step1: Your Ad layout 没有接入三图样式的广告的填充  
            mNativeAdView = View.inflate(mContext, R.layout.native_ad_layout, this);
            //get image url
            String mainImageUrl = ad.getAdCoverImageUrl();
            if (!TextUtils.isEmpty(mainImageUrl)) {
                ImageView imageViewMain = (ImageView) mNativeAdView
                        .findViewById(R.id.iv_main);
                imageViewMain.setVisibility(View.VISIBLE);
                VolleyUtil.loadImage(imageViewMain, mainImageUrl);
            }
			//接入三图样式的广告填充
			if(ad.getAdTypeName().equals(Const.KEY_CM) && ((Ad)ad.getAdObject()).getAppShowType() == Ad.SHOW_TYPE_NEWS_THREE_PIC){
                mNativeAdView = View.inflate(mContext,R.layout.native_ad_three_pics,this);
				//获取三图的广告图片uri
                List<String> pics = ad.getExtPics();
                ImageView img1 = (ImageView)mNativeAdView.findViewById(R.id.iv_pic1);
                ImageView img2 =(ImageView)mNativeAdView.findViewById(R.id.iv_pic2);
                ImageView img3 = (ImageView)mNativeAdView.findViewById(R.id.iv_pic3);
                List<ImageView> imgList = new ArrayList<ImageView>();
                imgList.add(img1);
                imgList.add(img2);
                imgList.add(img3);
                if(!pics.isEmpty()) {
                    for (int i = 0; i < imgList.size(); i++) {
                        VolleyUtil.loadImage(imgList.get(i), pics.get(i));
                    }
                }
            }else{
			 mNativeAdView = View.inflate(mContext, R.layout.native_ad_layout, this);
            //get image url
            String mainImageUrl = ad.getAdCoverImageUrl();
            if (!TextUtils.isEmpty(mainImageUrl)) {
                ImageView imageViewMain = (ImageView) mNativeAdView
                        .findViewById(R.id.iv_main);
                imageViewMain.setVisibility(View.VISIBLE);
                VolleyUtil.loadImage(imageViewMain, mainImageUrl);
           		 }
			}

			//get icon imageUri
 			String iconUrl = ad.getAdIconUrl();
            ImageView iconImageView = (ImageView) mNativeAdView
                    .findViewById(R.id.big_iv_icon);
            if (iconUrl != null) {
                VolleyUtil.loadImage(iconImageView, iconUrl);
            }
            //fill ad data
            TextView titleTextView = (TextView) mNativeAdView.findViewById(R.id.big_main_title);
            TextView subtitleTextView = (TextView) mNativeAdView.findViewById(R.id.big_sub_title);
            Button bigButton = (Button) mNativeAdView.findViewById(R.id.big_btn_install);
            TextView bodyTextView = (TextView) mNativeAdView.findViewById(R.id.text_body);
            titleTextView.setText(ad.getAdTitle());
            subtitleTextView.setText(ad.getAdSocialContext());
            bigButton.setText(ad.getAdCallToAction());
            bodyTextView.setText(ad.getAdBody());

        if (mNativeAd != null) {
            mNativeAd.unregisterView();
        }

        mNativeAd = ad;
        // step2: register view for ad
        mNativeAd.registerViewForInteraction(mNativeAdView);
```
_**注意:**必须注册view 否则展示以及点击将无法上报
```java
 // step2: register view for ad
 mNativeAd.registerViewForInteraction(mNativeAdView);
```
**注意:**退出广告展示页面时必须取消注册view，否则会导致内存泄露.
```java
 // unregister view for ad
 mNativeAd.unregisterView();
```

**注意:**Native广告样式的加载以及展示参考示例：
 [示例](https://github.com/CMAdSDK/android_sdk_china.git).