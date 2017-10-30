The MoPub SDK can mediate any native ad network SDK through our custom events capabilities. As a developer, this allows you to serve ads from multiple networks. In order to mediate third party native ads, you must have already [[integrated MoPub native ads|Native Ads Integration]].

We offer 'plug-and-play' native ad integrations for the following networks:

* **[Facebook Audience Network](https://developers.facebook.com/docs/audience-network/)**
* **[Flurry](https://developer.yahoo.com/flurry/docs/publisher/)**
* **[AdMob](https://firebase.google.com/docs/admob/android/quick-start)**

Note: Please refer to our [network supported page](http://www.mopub.com/resources/supported-mediation-partners/) for certified versions

To set up native integration for a different network, see our documentation on [[Custom Events]].

# Native Third-Party Integration Guide

#### 1. Set up a Third-Party Network in your MoPub Account

Facebook Audience Network Native Ads should be set up as custom native networks in your MoPub account. Instructions can be found on our Support Site:

* [Integrating Facebook Using Custom Events](http://www.mopub.com/how-to-integrate-fb-audience-network-using-custom-events/)

Other Third-party networks should also be set up as custom native networks in a similar fashion.

#### 2. Add the custom event files to your project

- **Integrating using the SDK AAR**
	Integrating using the AAR, the folder for ‘nativeads’ will not exist in your project files. Add the folder ‘nativeads’ into `com.mopub` under your app’s `src/` directory and copy the adapters from [extras/com/mopub/nativeads](https://github.com/mopub/mopub-android-sdk/tree/master/extras/src/com/mopub/nativeads) that you want to include into the folder.

- **Integrating using the SDK Source**
	The [extras/com/mopub/nativeads](https://github.com/mopub/mopub-android-sdk/tree/master/extras/src/com/mopub/nativeads) folder contains a set of custom events; simply copy the ones you want into `com.mopub.nativeads` into your app’s `src/` directory.

If you don't have the extras folders in your SDK, you will need to clone the MoPub SDK repo:

`git clone https://github.com/mopub/mopub-android-sdk.git`

Currently, our SDK supports the following third-party ad networks:

* Facebook Audience Network (`FacebookNative.java`)
* Flurry (`FlurryCustomEventNative.java`)
* AdMob (`GooglePlayServicesNative.java`)

#### 3. Link the third-party SDKs

Incorporate the third-party SDKs into your project. This typically involves having a line in your `build.gradle` file. Specific instructions can be found by visiting the ad networks' developer pages. For example:

```
dependencies {
    ...
    compile 'com.facebook.android:audience-network-sdk:4.15.0'
    compile 'com.flurry.android:ads:6.5.0'
    compile 'com.google.android.gms:play-services-ads:10.2.0'
}
```

#### 4. Add the appropriate renderers for each network

To ensure your native ad views are laid out as intended, create and register the appropriate renderer for each network. Don't forget the default `MoPubStaticNativeAdRenderer`. This varies on your integration. You only need to register the renderers once, and you should choose the most appropriate class to call it on. We recommend that you use the `MoPubRecyclerAdapter`.

**Creating the renderers:**
```
        // Some third party SDKs rely on the MoPub renderer as a default renderer.
        final MoPubStaticNativeAdRenderer staticAdRender = new MoPubStaticNativeAdRenderer(
                new ViewBinder.Builder(R.layout.native_ad_list_item)
                        .titleId(R.id.native_title)
                        .textId(R.id.native_text)
                        .mainImageId(R.id.native_main_image)
                        .iconImageId(R.id.native_icon_image)
                        .callToActionId(R.id.native_cta)
                        .privacyInformationIconImageId(R.id.native_privacy_information_icon_image)
                        .build());  
  
        // Facebook Audience Network
        final FacebookAdRenderer facebookAdRenderer = new FacebookAdRenderer(
                new ViewBinder.Builder(R.layout.native_ad_list_item)
                        .titleId(R.id.native_title)
                        .textId(R.id.native_text)
                        .mainImageId(R.id.native_main_image)
                        .iconImageId(R.id.native_icon_image)
                        .callToActionId(R.id.native_cta)
                        .privacyInformationIconImageId(R.id.native_privacy_information_icon_image)
                        .build());

        // Flurry
        Map<String, Integer> extraToResourceMap = new HashMap<>(3);
        extraToResourceMap.put(FlurryCustomEventNative.EXTRA_SEC_BRANDING_LOGO,
                R.id.flurry_native_brand_logo);
        extraToResourceMap.put(FlurryCustomEventNative.EXTRA_APP_CATEGORY,
                R.id.flurry_app_category);
        extraToResourceMap.put(FlurryCustomEventNative.EXTRA_STAR_RATING_IMG,
                R.id.flurry_star_rating_image);
        ViewBinder flurryBinder = new ViewBinder.Builder(R.layout.native_ad_flurry_list_item)
                .titleId(R.id.flurry_native_title)
                .textId(R.id.flurry_native_text)
                .mainImageId(R.id.flurry_native_main_image)
                .iconImageId(R.id.flurry_native_icon_image)
                .callToActionId(R.id.flurry_native_cta)
                .addExtras(extraToResourceMap)
                .build();
        FlurryViewBinder flurryViewBinder = new FlurryViewBinder.Builder(flurryBinder)
                .videoViewId(R.id.flurry_native_video_view)
                .build();
        final FlurryNativeAdRenderer flurryRenderer = new FlurryNativeAdRenderer(flurryViewBinder);  
  
        // AdMob
        final GooglePlayServicesAdRenderer googlePlayServicesAdRenderer = new GooglePlayServicesAdRenderer(
                new ViewBinder.Builder(R.layout.native_ad_list_item)
                        .titleId(R.id.native_title)
                        .textId(R.id.native_text)
                        .mainImageId(R.id.native_main_image)
                        .iconImageId(R.id.native_icon_image)
                        .callToActionId(R.id.native_cta)
                        .privacyInformationIconImageId(R.id.native_privacy_information_icon_image)
                        .build());
```

**There are a few ways to use the MoPub Native SDK. Only choose one of these for your integration.**

- Our recommendation is that you use `RecyclerView` with `MoPubRecyclerAdapter`:
```
        MoPubRecyclerAdapter classThatRegistersAdRenderers = new MoPubRecyclerAdapter(...);
```

- If you're using the `MoPubStreamAdPlacer`:
```
        MoPubStreamAdPlacer classThatRegistersAdRenderers = new MoPubStreamAdPlacer(...);
```

- If you're using the `MoPubAdAdapter`:
```
        MoPubAdAdapter classThatRegistersAdRenderers = new MoPubAdAdapter(...);
```

- If you're using `MoPubNative` for manual integration:
```
        MoPubNative classThatRegistersAdRenderers = new MoPubNative(...);
```

**Then register the ad renderers based on the way you're using the MoPub Native SDK.**  
**Make sure to register the default `MoPubStaticNativeAdRenderer` last:**
```
        classThatRegistersAdRenderers.registerAdRenderer(googlePlayServicesAdRenderer);
        classThatRegistersAdRenderers.registerAdRenderer(flurryRenderer);
        classThatRegistersAdRenderers.registerAdRenderer(facebookAdRenderer);
        classThatRegistersAdRenderers.registerAdRenderer(staticAdRender);
```

#### 5. You're good to go!
Be sure to set up corresponding network campaigns and target the proper ad units in your MoPub account. For additional questions, take a look at our [Support Center](http://www.mopub.com/resources/docs/).