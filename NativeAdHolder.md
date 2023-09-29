Native Ad Holders communicate with the Native Ad Manager to send ad requests and receive ad fills. It is the packaging unit of a single native ad placement in your scene and handles how and when to make Ad requests.

<img width="537" alt="Native Ad Holder 1 2 8 " src="https://github.com/GreedyGame/sdkone-unity_native_ads_plugin/assets/130293356/2ed4f9a1-efca-4345-9ed0-767cedcc5b29">

## Properties

| Name  | Description |
| ------------- | ------------- |
| **AdTag**| This tag can be used to identify an Ad placement in your game and track log events. Make sure they are unique.|
| **UsePriorityCache** </n> Is On Screen For Time| This tag can be used to identify an Ad placement in your game and track log events. Make sure they are unique.|

||
| **Placeholder**| This game object will be shown before the Ad loads and will get disabled once the ad is loaded.
| **AdDisplay**| Reference to the default [NativeAdDisplayHandler](https://github.com/GreedyGame/sdkone-unity_native_ads_plugin/wiki/NativeAdDisplayHandler) component which will determine how the native ad is shown once it is loaded.
|MORE FORMATS (Optional) | You can add more display variations. At runtime, the plugin selects the best variant based on the ad received. |
| **LandscapeAdFormats**| List of NativeAdDisplayHandlers tailored for Ads with a Landscape product image.
| **PortraitAdFormats**| List of NativeAdDisplayHandler tailored for Ads with a Portrait product image.
| **NonMediaType**| List of NativeAdDisplayHandler which handles cases when the advertisement does not have a product image.
||
||
||
| **Canvas**| Reference to the parent canvas component.|
||
|| AD FETCH OPTIONS|
| **AutoFetch**| If enabled, the Ad will automatically be requested in OnEnable for the Game Object|
|**TriggerFetchWithCollider**| If enabled, the Ad request will be made when a collider with a certain tag enters inside the bounds of the attached collider component.|
|**TriggerOnCollisionWithTag**| The game object Tag that will trigger the Ad request if TriggerFetchWithCollider is enabled|
||If both the above are deselected, the Ad Holder expects you to invoke FetchAd() manually from another script |
||
||
|**UsePreCachedAds**| If enabled, the Native Ad Holder will use pre-cached Ads from the PubScaleManager. Recommended for ad placements that have short on-screen time. <br><br> This option has a higher runtime memory footprint compared to the Native Ad Holder making its own Ad Requests. <br><br> Note: Even when using pre-cached ads you still have to use one of the Ad Fetch mechanisms stated above (or invoke FetchAd() manually from another script) to trigger the request to PubScaleManager. |
||
|**RefreshDelay**| The Native Ad Holder makes a new ad request using this delay value after an impression is registered on the current ad displayed. The recommended value is 30s after an impression. |


## Events

| Name  | Description |
| ------------- | ------------- |
| **Event_AdRequest**| Action Raised before the referenced **NativeAdHolder** component request for new Ad.
| **Event_OnNativeAdActive**| Action Raised when any **NativeAdHolder** component gets activated in the scene.
| **Event_AdLoaded**| Action Raised when the referenced **NativeAdHolder** component recieves its Ad fill request.
| **Event_AdFailed**| Action Raised when the referenced **NativeAdHolder** component was unable complete the Ad fill request.
| **Event_AdImpression**| Action Raised when the referenced **NativeAdHolder** component registers impression for the active Ad.
| **Event_AdClicked**| Action Raised when the referenced **NativeAdHolder** component registers click for the active Ad.
| **Event_AllRetryAttemptsFailed**| Action Raised when the referenced **NativeAdHolder** all retry attempts for Ad fill is exhausted.


## Public Methods

All these methods can be overloaded

| Name  | Description |
| ------------- | ------------- |
| **FetchAd**| Generates request for a new Ad.
| **DisableAd**| Switch between the Ad loading state and the Ad filled state. (⚠️ Native Ad can register to click events even if they are overlapped by other UI components make sure to call this function with a false argument to disable click detection). <br><br> The AdDisplayHandler is disabled and the placeholder object is activated.
| **StopRefresh**| Stops the Ad unit refresh calls.