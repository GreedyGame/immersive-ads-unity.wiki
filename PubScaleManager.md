The PubScaleManager handles initialization and all the requests and responses for Native ads. It is a singleton component that can be accessed from anywhere. Native ads won't work if this component is missing from the scene.

## Properties

| Name  | Description |
| ------------- | ------------- |
| **IsInitialized**| Use to check if the PubScale SDK is initialized |
| **HasDemandConfig**| Use to check if Ad Config from our server has been received |
||

## Events

| Name  | Description |
| ------------- | ------------- |
| **[LogHandler](https://github.com/GreedyGame/sdkone-unity_native_ads_plugin/wiki/NativeAdManager#loghandler)**| Action Raised when there is any log from ad components.

## LogHandler

Action is Raised when there is any log from ad components.

```
using UnityEngine;
using PubScale.SdkOne.NativeAds;

public class LogTest: MonoBehaviour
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