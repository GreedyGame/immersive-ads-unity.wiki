![image (2)](https://github.com/GreedyGame/sdkone-unity_native_ads_plugin/assets/98257601/ef09f10c-74d4-46b5-b1c0-1fc57c655521)


The Native Ad Manager handles all the requests and responses for the Native ads. It is a singleton component that can be accessed from anywhere. Naive ads won't work if this component is missing from the scene.

## Properties

| Name  | Description |
| ------------- | ------------- |
|  **UseTestMode** | Toggles test ads that use test Ad IDs instead of live Ad IDs. All the logs would be visible in the console if test mode is on.
| **EnablePluginLogsInRelease**| Forcefully enable logs if test mode is off.
| **FallbackAdID**| The Ad id to use in case there is a delay in response from the demand server.
| **DontDestroyOnSceneChange**| Do not destroy the Native Ad Manager instance Object when loading a new scene.
| **PreCachedAdUnitID**| Ad ID to use for precaching the Ads.
| **PreCachedAdsCount**| The number of Ads to precache (⚠️ May reduce show rate if the value is high).
| **UseAdaptiveColorDetection**| If turned on the background color of the Ad Icon image is adjusted so that the icon image is always visible. For example, If the ad icon image is white then the background color is adjusted to black so that the Ad icon image is always visible. (⚠️ This has some impact on performance).
|**ADMOB_NATIVE_TEST_ID**| Admob test Ad Id for testing native ads.

## Events

| Name  | Description |
| ------------- | ------------- |
| **[LogHandler](https://github.com/GreedyGame/sdkone-unity_native_ads_plugin/wiki/NativeAdManager#loghandler)**| Action Raised when there is any log from ad components.

## LogHandler

Action Raised when there is any log from ad components.

```
using UnityEngine;
using PubScale.SdkOne.NativeAds;
public class LogTest : MonoBehaviour
{   
    
    void Start()
    {
        NativeAdManager.LogHandler += NativeAdManager_LogHandler;

    }
    private void OnDestroy()
    {
        NativeAdManager.LogHandler -= NativeAdManager_LogHandler;

    }
   private void NativeAdManager_LogHandler(string eventName,NativeAdHolder holderRef)
    {
        Debug.Log(eventName);
    }
}
```