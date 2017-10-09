# Integration Types Overview
MoPub mainly provides three types of integration methods for native ads, each of them has different degree of convenience and flexibility.  

## Ad Placer Integration
The Ad Placer approach facilitates loading native ads and placing them into a content stream in an app (in-feed layout). The SDK provides classes: MoPubAdAdapter, MoPubRecyclerAdapter that wraps your existing Adapter subclass to insert ads into a ListView, GridView, RecyclerView.  For situations where the MoPub ad adapter doesn’t work in your view or if you wish to avoid wrapping your original adapter, you can use MoPubStreamAdPlacer directly instead.

[Sample Code](https://github.com/mopub/mopub-android-sdk/tree/master/mopub-sample/src/main/java/com/mopub/simpleadsdemo)
 
## Manual Integration
The Manual approach is suitable for where the native ad placement is a single view, or in a content stream but when specific flexibility cannot be fulfilled by using the Ad Placer approach. With this integration, you may use MoPubNative class to request and load ads. SDK provides AdapterHelper to get a pre-populated view containing the rendered ad content and required tracking events, which allows you to easily add the ad view into your parent view. However, publishers have to manually handle ad requests, ad expiring and cases where there is no fill. 

[Sample Code](https://github.com/MoPub-Solutions-Eng/manual-native)

## Custom Manual Integration 
The Custom Manual approach gives publishers the ability to extract ad assets and render them manually. This approach provides an additional degree of customization but also complexity, useful for use cases where more control over ad assets or ad view is needed. Same as Manual approach, with this integration, publishers have to manually handle ad requests, ad expiring and cases where there is no fill. 
Please do note as this is a customized approach, MoPub may not able to render fully technical support.

[Sample Code](https://github.com/MoPub-Solutions-Eng/custom-manual-native)

# Choose the Right Integration Type for Your Native Ad 

In order to determine the native ad integration type for your app, we provide the following chart to walk you through the decision process, which outlined two aspects for you to consider. Based on your ideal: 

 - [Ad Request Mechanism](https://github.com/MoPub-Solutions-Eng/mopub.wiki.android.native.betasite/wiki/Native-Ad-Integration-Types-Overview-(Draft)#based-on-your-ad-request-mechanism) 
 - [Ad Presentation](https://github.com/MoPub-Solutions-Eng/mopub.wiki.android.native.betasite/wiki/Native-Ad-Integration-Types-Overview-(Draft)#based-on-your-ad-presentation) 
 
 ![enter image description here](https://user-images.githubusercontent.com/6625982/31266512-adba1412-aaa6-11e7-9cd3-b80d3ec98bac.png)

## Based on Your Ad Request Mechanism 
The first aspect to determine integration type is to ask yourself - how do you want to request your native ads in your app: 

### I. Request ad in current Activity
> *Integration type consideration: Ad Placer > Manual > Custom Manual* 

In a simple case where publisher just want to request and render ad in the same activity present in view, either integrations types can be leveraged here. 


### II. Request ad in AsyncTask

> *Integration type consideration: Manual > Custom Manual*

For publishers who are performance-minded, and have robust apps, may want to to request ads asynchronously in AyncTask and not slow down performance. 

An AsyncTask can be its own class, or can be bundled within an Activity. It has three stages, of which the second stage performs work away from the main thread. This time away from the main thread can be used for intensive tasks. As illustrated below, publishers just need to surface back to the main thread when then instantiate their MoPubNative object. To request subsequent ads, sequentially rerun the AsyncTask. In this case, the ideal approach will be using Manual or Custom Manual integrations. 

[Sample Code](https://github.com/MoPub-Solutions-Eng/manual-native-asynctask)

![INSERT IMAGE](https://user-images.githubusercontent.com/6625982/31266601-20d9fef8-aaa7-11e7-8dbc-a483045af0fe.png)



### III. Request Ad in Extended Application Class

> *Integration type consideration: Manual > Custom Manual*

For publishers who want to to request ads in another activity or outside an activity, may have to leverage a global ad loader class, which is accessible from everywhere inside the app. 
Code inside the Application class is the first to run on app launches, and can run outside an Activity via a global Context. In this sample, the ad is only requested once per app launch. To request another ad, terminate the app and relaunch it. There are basic and advanced ways to achieve this:



##### a. Extending Application Class (Basic)
Have a one-time global ad loader accessible across Activities:

[Sample Code](https://github.com/MoPub-Solutions-Eng/extending-application)

![enter image description here](https://user-images.githubusercontent.com/6625982/31266633-44370ce2-aaa7-11e7-8967-488bc4d68ad8.png)

##### b. Extending Application Class (Advanced):
 Allows to request ads across Activities on demand. The logic is reusable.

[Sample Code](https://github.com/MoPub-Solutions-Eng/extending-application-advanced)

![Advanced](https://user-images.githubusercontent.com/6625982/31266642-50003b0c-aaa7-11e7-8268-c6673cffd36e.png)

## Based on Your Ad Presentation
The second aspect to determine which integration type is to ask yourself - how do you want to present your ad the app:

### In-Feed Ad View 

> *Integration type consideration: Ad Placer > Manual > Custom Manual*

To place native ad in continuous content feed, we strongly recommend to use Ad Placer integration, having the SDK handle everything for you. As mentioned in previous section, the SDK provides pre-built adapters to facilitating placing ad in List, Recycler or Grid view, or you can build own adapter to place in your custom stream.  

For some cases, like requiring specific ad request mechanism outlined in the previous section, you might consider to use Manual or Custom Manual integrations to request few single ad views and inject them into your own layout to achieve the same effect.   

 ![enter image description here](https://user-images.githubusercontent.com/6625982/31308548-fced3e42-abaa-11e7-8f2c-5f6f423c2861.png)

### Single Ad View 

> *Integration type consideration: Manual > Custom Manual*

To place native ad in a single ad slot, like what normally 300x250 banner ad is placed, we recommend to use Manual integration.      

    INSERT IMAGE


