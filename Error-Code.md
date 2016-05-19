
####Error Code

<table>
<tbody>
<tr><td>ErrorCode</td><td>Cause</td><td>Solution</td></tr>
<tr><td>10001</td><td>Failed to load the configuration file</td><td>Confirm wether configed the file in the Advertising platform</td></tr>
<tr><td>10002</td><td>Have no Ad data</td><td>Make sure Ads get ready in the Advertising platform</td></tr>
<tr><td>10003</td><td>Internal Error</td><td>Please feed back,we will check out.</td></tr>
<tr><td>10004</td><td>Time out</td><td>The current network is unstable or the network is slow, please checkthe network environment or try again later</td></tr>
<tr><td>10005</td><td>The mediation adapter in the sdk not match the configuration file.</td><td>Make sure the name of adapter in configuration file match with the adapter offered you.</td></tr>
<tr><td>10006</td><td>NETWORK_ERROR</td><td>The error code has been discontinued.</td></tr>
<tr><td>10007</td><td>Too frequently to load ad</td><td>Please retrying latert or clear the application data and retry.</td></tr>
<tr><td>10008</td><td>PICKS_LOAD_ERROR</td><td>The error code has been discontinued.</td></tr>
<tr><td>10009</td><td>Wrong parameters</td><td>Wrong parameters</td></tr>
<tr><td>10010</td><td>The size of CMNativeBannerView not seted.</td><td>Please call setAdSize(CMBannerAdSize adSize),set the size of the CMNativeBannerView.</td></tr>
<tr><td>10011</td><td>The configuration file not contains the posid used. </td><td>Confirm the configuration file configed correct in the Advertising platform.</td></tr>
<tr><td>10012</td><td>The method of applicationInit not compeleted before call loadAd().</td><td>CMAdManager.applicationInit(Context context, String mid, String channelId) should have completed before call loadAd(),we suggested that integrate the applicationInit in the class of Application.</td></tr>
<tr><td>10013</td><td>Mid not match with posid.</td><td>Check wether the mid match with the posid.</td></tr>
<tr><td>10014</td><td>No any loader called.</td><td>Confirm wether configed the proguard file.</td></tr>
<tr><td>10015</td><td>The length of posid not correct</td><td>Please check the posid,make sure it's right.posid should like “1094101”.</td></tr>
<tr><td>10016</td><td>The type of Ad manager used not match with the configuration file.</td><td>Make sure the type of Ad manager used match with the configuration file in the Advertising platform.</td></tr>
</tbody>
</table>