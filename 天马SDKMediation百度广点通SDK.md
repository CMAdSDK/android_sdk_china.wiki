该文档主要是介绍了，天马sdk 如何接入百度、广点通广告


   **注意:在接入百度、广点通之前需要先看入门简介**;

以下是天马sdk接入百度、广点通的具体步骤:

1.通过github获取百度广点通的架包以及接入adapter([下载天马SDK](https://github.com/CMAdSDK/android_sdk_china)) 
 
2.Androidmanifest中添加权限，混淆脚本添加混淆、adapter以及架包放到指定路径.


##2.添加相应的内容到项目中.
#### 2.1、添加依赖的架包;
```gradle

百度 需要在 gradle 文件中添加:

compile files('libs/xxxx.jar') or compile fileTree(dir:'libs', include:['*.jar'])

广点通 需要在 gradle 文件中添加:

 compile files('libs/xxxx.jar') or compile fileTree(dir:'libs', include:['*.jar'])

```
####2.2、将adapter添加到对用的文件中;

创建一个新的文件夹，文件名称为 “com.cmcm.adsdk.adapter”,然后将百度或者广点通的adapter放到该路径下。

####2.3、Androidmanifest中添加权限声明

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
添加meta以及activity标签

```xml
  <meta-data  android:name="BaiduMobAd_APP_ID" android:value="You Baidu AppId" />
     <activity
          android:name="com.baidu.mobad.feeds.BaiduActivity"
          android:configChanges="keyboard|keyboardHidden|orientation" />
```

如果接入广点通，添加一下权限:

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
添加service以及activity标签

```xml
  <service android:name="com.qq.e.comm.DownloadService" android:exported="false" />
  <activity android:name="com.qq.e.ads.ADActivity" android:theme="@android:style/Theme.Translucent" />
```
```
####2.4、添加混淆脚本

如果接入百度，添加一下混淆脚本:

<!--for 百度 -->
  	-keep class com.baidu.mobad.feeds.** {
          public *;
      }
<!--for 百度-->



如果接入广点通，添加一下混淆脚本:

<!--for 广点通 -->
  	-keep class com.qq.e.**{
    	public protected *;
	}

	-keep class com.tencent.gdt.**{
    	public protected *;
	}

<!--for 广点通-->



