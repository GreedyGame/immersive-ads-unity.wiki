The Native Ad Manager handles initialization and all the requests and responses for Native ads. It is a singleton component that can be accessed from anywhere. Native ads won't work if this component is missing from the scene.

![image](https://github.com/GreedyGame/sdkone-unity_native_ads_plugin/assets/130293356/a0a1e326-8ac2-4a48-894a-155710e283a2)

## Properties

| Name  | Description |
| ------------- | ------------- |
|  **UseTestMode** | Toggles test ads that use test Ad IDs instead of live Ad IDs. All the plugin logs will be visible in the console if test mode is on.
| **EnablePluginLogsInRelease**| Force enable logs if test mode is off.
| **FallbackAdID**| The Ad id to use in case there is a delay in response from our Ad Config server.
| **DontDestroyOnSceneChange**| You can choose between using a single persistent Manager for all scenes or placing a different Manager instance in each scene with Native Ads. We recommend using a Persistent Native Ad Manager.
| **PreCachedAdsCount**| The number of Ads to precache (⚠️ Avoid pre-caching more ads than your game needs. It will affect Ad performance due to wasted ad fills).
| **UseAdaptiveColorDetection**| If turned on, the color of the Ad Icon background image is adjusted so that the Ad Icon (Brand Logo) image is always visible. For example, If the ad icon image is white then the background color is adjusted to black so that the Ad Icon image is always visible.
|**ADMOB_NATIVE_TEST_ID**| Admob test Ad Id for testing native ads.

## Events

| Name  | Description |
| ------------- | ------------- |
| **[LogHandler](https://github.com/GreedyGame/sdkone-unity_native_ads_plugin/wiki/NativeAdManager#loghandler)**| Action Raised when there is any log from ad components.

## LogHandler

Action is Raised when there is any log from ad components.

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