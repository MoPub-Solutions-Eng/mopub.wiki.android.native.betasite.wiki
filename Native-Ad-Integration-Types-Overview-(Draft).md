# Integration types overview
MoPub provides the following three types of approaches to integrate native ads. They have different degrees of convenience and flexibility.

## Ad Placer integration
This approach uses the MoPubStreamAdPlacer to facilitate loading native ads into an app's content stream (i.e. a scrolling list). The MoPub SDK provides a MoPubAdAdapter and a MoPubRecyclerAdapter that wrap your existing adapter subclasses to insert ads into a ListView and RecyclerView, respectively. This approach has the advantage of letting the MoPub SDK handle automatically requesting new ads when needed, inserting them into the stream of content, and handling impression tracking and clicks. By default, three native ads will be requested and cached initially, then the SDK will request one at a time as a user scrolls through the feed. Each ad's expiration time starts once the ad is loaded/cached, after 4 hours the SDK will mark these ads for clean up by the OS.

[Sample Code](https://github.com/MoPub-Solutions-Eng/adplacer-recyclerview/blob/master/app/src/main/java/mopub/com/adplacerwithrecyclerview/MainActivity.java)
 
## Manual integration
This approach is suitable for when the native ad placement is a single view, or in a content stream but when specific flexibility cannot be fulfilled by using the Ad Placer approach. With this method, you will use the MoPubNative class to request and load ads. The MoPub SDK provides an AdapterHelper that you can use to retrieve a pre-populated view containing the rendered ad content and required tracking events. That allows you to easily add the ad view into your parent view. However, publishers have to manually handle ad requests, ad expiration, and cases when there are no fills.

[Sample Code](https://github.com/MoPub-Solutions-Eng/manual-native/blob/master/app/src/main/java/com/example/vchau/androidmanualnativestatic/MainActivity.java)

## Custom Manual integration 
The Custom Manual approach gives publishers the ability to extract ad assets and render them manually. This approach provides an additional degree of customization, and is useful for cases where more control over ad assets or ad view is needed. Same as the Manual approach, with this integration, publishers have to manually handle ad requests, ad expiring and cases where there is no fill. 

As this is a customized approach, MoPub may not be able to provide technical support.

[Sample Code](https://github.com/MoPub-Solutions-Eng/custom-manual-native/blob/master/app/src/main/java/mopub/com/androidcustommanualnativestatic/MainActivity.java)

# Choose the right integration type 

In order to determine the right native ad integration for your app, the below decision tree can be referenced: 

 - [Ad Request Mechanism](https://github.com/MoPub-Solutions-Eng/mopub.wiki.android.native.betasite/wiki/Native-Ad-Integration-Types-Overview-(Draft)#based-on-your-ad-request-mechanism) 
 - [Ad Presentation](https://github.com/MoPub-Solutions-Eng/mopub.wiki.android.native.betasite/wiki/Native-Ad-Integration-Types-Overview-(Draft)#based-on-your-ad-presentation) 
 
 ![enter image description here](https://user-images.githubusercontent.com/6625982/31266512-adba1412-aaa6-11e7-9cd3-b80d3ec98bac.png)

## Based on Your Ad Request Mechanism 
You can begin your decision process by thinking about how you want to request ads. 

### I. Request ad in your current Activity
> *Integration type consideration: Ad Placer > Manual > Custom Manual* 

In a simple case where publishers want to request and render ads in the same Activity, either integrations types (Manual and Custom Manual) can be leveraged here. 

### II. Request ad in an AsyncTask

> *Integration type consideration: Manual > Custom Manual*

If you are performance-minded, and have robust apps, you may want to to request ads asynchronously in an AsyncTask away from other heavy app activities. 

An AsyncTask can be its own class, or can be bundled within an Activity. It has three stages, of which the second stage performs work away from the main thread. This time away from the main thread can be used for intensive tasks. As illustrated below, publishers need to surface back to the main thread when they instantiate their MoPubNative object. To request subsequent ads, sequentially rerun the AsyncTask. In this case, the ideal approach will be using Manual or Custom Manual integrations. 

[Sample Code](https://github.com/MoPub-Solutions-Eng/manual-native-asynctask)

![INSERT IMAGE](https://user-images.githubusercontent.com/6625982/31266601-20d9fef8-aaa7-11e7-8dbc-a483045af0fe.png)

### III. Request ad in your Application class

> *Integration type consideration: Manual > Custom Manual*

If you want to request ads in another Activity or outside An activity, you may have to leverage a global (Application-level) ad loader class, which is accessible from everywhere inside the app. Code inside the Application class is the first to run on app launches, and can run outside an Activity via a global Context. In this sample, the ad is only requested once per app launch. To request another ad, terminate the app and relaunch it. The Advanced example allows the above logic to be reusable, so that you do not have to relaunch your app.

##### a. Extending Application Class (Basic)
Have a one-time global ad loader accessible across Activities:

[Sample Code](https://github.com/MoPub-Solutions-Eng/extending-application)

![enter image description here](https://user-images.githubusercontent.com/6625982/31266633-44370ce2-aaa7-11e7-8967-488bc4d68ad8.png)

##### b. Extending Application Class (Advanced):
 Allows ads to be requested on demand across Activities. The logic is reusable.

[Sample Code](https://github.com/MoPub-Solutions-Eng/extending-application-advanced)

![Advanced](https://user-images.githubusercontent.com/6625982/31266642-50003b0c-aaa7-11e7-8268-c6673cffd36e.png)

## Based on ad presentation
If you do not want to orient your decision process around the ad request, you can approach it from the ad presentation perspective.

### In-Feed Ad View 

> *Integration type consideration: Ad Placer > Manual > Custom Manual*

To place native ad in continuous content feed, we strongly recommend to use Ad Placer integration, having the SDK handle everything for you. As mentioned in the previous section, the SDK provides pre-built adapters to facilitating placing ad in a ListView, RecyclerView or GridView, or you can build own adapter to use in your custom stream.  

For cases where there is a mix of a content stream and specific requirements for either the Manual/Custom Manual approach, you could request a few single ad views and inject them into your own layout to achieve the same effect.   

 ![enter image description here](https://user-images.githubusercontent.com/6625982/31308548-fced3e42-abaa-11e7-8f2c-5f6f423c2861.png)

### Single Ad View 

> *Integration type consideration: Manual > Custom Manual*

To place native ad in a single ad slot, like a regular 300x250 banner ad, we recommend using the Manual approach. Via AdapterHelper, the SDK will return a pre-populated ad view with trackers integrated, so you can display that at a desired place.      

    INSERT IMAGE

