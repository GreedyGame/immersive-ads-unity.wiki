Unlock new revenue streams while maintaining a delightful gaming experience for your players.

This plugin seamlessly integrates native advertising into your Unity games. It includes customizable ad formats enabling you to choose the best fit for your game and target audience. The plugin provides a straightforward integration process, allowing developers to quickly implement native ads and monetize their games more efficiently.

The **PubScaleManager **handles initialization and all the requests and responses for Native ads. It is a singleton component that can be accessed from anywhere. Native ads won't work if this component is missing from the scene.

**NativeAdHolder**s communicate with the Native Ad Manager to send ad requests and receive ad fills. It is the packaging unit of a single native ad placement in your scene and handles how and when to make Ad requests.

Finally, **NativeAdDisplayHandler** is the component that takes a native Ad from the Native Ad Holder and displays it. It handles presentation and decides how the Ad looks.

NativeAdStatusVisualiser is a debug component that helps visualizes the impression, click and Ad failed events in Test Mode.

# Components

1. **[PubScaleManager](https://github.com/GreedyGame/sdkone-unity_native_ads_plugin/wiki/NativeAdManager)** 
2. **[NativeAdHolder](https://github.com/GreedyGame/sdkone-unity_native_ads_plugin/wiki/NativeAdHolder)** 
3. **[NativeAdDisplayHandler](https://github.com/GreedyGame/sdkone-unity_native_ads_plugin/wiki/NativeAdDisplayHandler)** 
4. **[NativeAdStatusVisualiser](https://github.com/GreedyGame/sdkone-unity_native_ads_plugin/wiki/NativeAdStatusVisualiser)** 
