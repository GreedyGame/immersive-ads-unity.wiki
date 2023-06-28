![image](https://github.com/GreedyGame/sdkone-unity_native_ads_plugin/assets/98257601/dfd027cb-deea-438d-aeb4-3bb3a7db5f7b)


This component takes a native Ad from the **Native Ad Holder** and displays it. It handles how the Ad looks.

## Properties

| Name  | Description |
| ------------- | ------------- |
| **adIconImgHolder**| Reference to the background image component that holds the Ad Icon Image.
| **adIconImg**| Reference to the image component that renders the Ad Icon graphic. 
| **adChoicesImg**| Reference to the image component that renders the Ad choices graphic. 
| **imageTextures**|  Reference to the image component that renders the Ad media graphic. 
| **adHeadlineTxt**|  Reference to the TextMeshProUGUI component that renders the Ad headline text.
|**adCallToActionTxt**| Reference to the TextMeshProUGUI component that renders the Ad call to action text.
|**adAdvertiserTxt**| Reference to the TextMeshProUGUI component that renders the Ad advertiser text.
|**bodyTxt**| Reference to the TextMeshProUGUI component that renders the Ad body text.
|**priceTxt**| Reference to the TextMeshProUGUI component that renders the Ad price text.
|**storeTxt**| Reference to the TextMeshProUGUI component that renders the Ad store text.
|**starTypeVisuals**| The parent transform that holds starRatingStroke and starRatingFill.
|**starRatingStroke**| Reference to the Image component that renders the outline for the star rating of the Ad product.
|**starRatingFill**| Reference to the Image component that renders the fill for the star rating of the Ad product.
|**starTypeText**| The parent transform that holds starRatingTxt component.
|**starRatingTxt**| Reference to the TextMeshProUGUI component that renders the Ad star rating text.
|**AdIconDarkBgTint**| The dark tint color value to use for **AdIconImgHolder** component if the **AdIconImg** is light.
|**AdIconLightBgTint**| The light tint color value to use for **AdIconImgHolder** component if the **AdIconImg** is dark.

## Public Methods

All these methods can be overloaded

| Name  | Description |
| ------------- | ------------- |
| **FillAndRegister**| Fills the individual Ad component according to the availability and registers them for click and impression detection.
| **FindBackgroundColor**| Finds the background color for the provided Texture2D and assigns the color to the provided Image.

## Companion Display

There may be cases in which you want to split the rendering of the Ad and impression or click detection for the Ad to separate game objects. To achieve this you can override the **Native Ad Display Handler**.

1. Make a new script CompanionDisplayer and assign it to the **adDisplay** field of the Native Ad Holder component.
```
using GoogleMobileAds.Api;
using System;
using UnityEngine;

namespace PubScale.SdkOne.NativeAds.Sample
{
    /// <summary>
    /// Sends the fill to the native companion unit
    /// </summary>
    public class CompanionDisplayer : NativeAdDisplayHandler
    {
        public static event Action<NativeAd> FillCompanion;
        public override void FillAndRegister(NativeAd nativeAd, bool registerElement = true)
        {
            Debug.Log("Fill the Companion");
            base.FillAndRegister(nativeAd, false);
            FillCompanion?.Invoke(nativeAd);
        }
    }
}
```
2. Make a new script NativeCompanion and attach it to any gameobject.

```
using GoogleMobileAds.Api;
using UnityEngine;

namespace PubScale.SdkOne.NativeAds.Sample
{
    /// <summary>
    /// Shows and fill the UI native ad unit when requested
    /// </summary>
    public class NativeCompanion : MonoBehaviour
    {
        [SerializeField] private NativeAdDisplayHandler companionDisplay;

        private void OnEnable()
        {
            CompanionDisplayer.FillCompanion += CompanionDisplayer_FillCompanion;   //Subscrilbe to fill the native ad when requested
        }

        private void OnDisable()
        {
            CompanionDisplayer.FillCompanion -= CompanionDisplayer_FillCompanion;    //Unsubscrilbe to fill the native ad when requested
        }
        private void CompanionDisplayer_FillCompanion(NativeAd nativeAd)
        {
            companionDisplay.FillAndRegister(nativeAd, true);
        }
    }
}
```
3. Assign any Native Ad display handler to the companion display field of NativeCompanion.
4. This way CompanionDisplayer will only render the Ad and CompanionDisplay component will register the click and impression.