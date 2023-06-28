![image (1)](https://github.com/GreedyGame/sdkone-unity_native_ads_plugin/assets/98257601/642a31c5-3a54-432e-b993-a938c9d558a8)



Native Ad holder communicates with Native Ad Manager to send and receive ads requests. It handles how and when to load Ads.


## Properties

| Name  | Description |
| ------------- | ------------- |
| **AdTag**| This tag can be used to identify Ad placement and track log events.
| **Placeholder**| This game object will be shown before the Ad loads and will get disabled once the ad is loaded.
| **AdDisplay**| Reference to the default [NativeAdDisplayHandler](https://github.com/GreedyGame/sdkone-unity_native_ads_plugin/wiki/NativeAdDisplayHandler) component which will show the ad once it is loaded.
| **LandscapeAdFormats**| List of NativeAdDisplayHandler component which supports Landscape media Ad formats.
| **PortraitAdFormats**| List of NativeAdDisplayHandler component which supports Portrait media Ad formats.
| **NonMediaType**| List of NativeAdDisplayHandler component which supports Ad formats without any media.
| **Canvas**| Reference to the parent canvas component.
| **AutoFetch**| If turned on the Ad will load automatically. (⚠️ This may decrease your ad show rate).
|**TriggerFetchWithCollider**| If enabled Ad will only load when a collider with the "TriggerOnCollisionWithTag" tag enters inside the bounds of the attached collider component.
|**TriggerOnCollisionWithTag**| The game object tag that will send an Ad request after the collision if Auto Fetch is off.
|**UsePreCachedAds**| If turned on pre-cached Ads from the Native Ad Manager will be used to fulfill the Ad request.
|**RefreshDelay**| The time delay between two new Ad requests after the impression is registered.


## Events

| Name  | Description |
| ------------- | ------------- |
| **Event_OnNativeAdActive**| Action Raised when any **NativeAdHolder** component gets activated in the scene.
| **Event_AdLoaded**| Action Raised when the referenced **NativeAdHolder** component recieves its Ad fill request.
| **Event_AdFailed**| Action Raised when the referenced **NativeAdHolder** component was unable complete the Ad fill request.
| **Event_AdImpression**| Action Raised when the referenced **NativeAdHolder** component registers impression for the active Ad.
| **Event_AdClicked**| Action Raised when the referenced **NativeAdHolder** component registers click for the active Ad.
| **Event_AdRefresh**| Action Raised before the referenced **NativeAdHolder** component request for new Ad.


## Public Methods

All these methods can be overloaded

| Name  | Description |
| ------------- | ------------- |
| **InitAd**| Registers the Ad unit with the Native Ad manager and activates the loading state.
| **FetchAd**| Generates request for a new Ad.
| **DisableAd**| Switch between the Ad loading state and the Ad filled state.(⚠️ Native Ad can register to click events even if they are overlapped by other UI components make sure to call this function with a false argument to disable click detection)
| **StopRefresh**| Stops the Ad unit refresh calls.