Native Ad Integration Methods for Android
Integration Overview
MoPub mainly provides three types of integration methods for native ads, each of them has different degree of convenience and flexibility.  

Ad Placer Integration
The Ad Placer approach facilitates loading native ads and placing them into a content stream in an app (in-feed layout). The SDK provides classes: MoPubAdAdapter, MoPubRecyclerAdapter that wraps your existing Adapter subclass to insert ads into a ListView, GridView, RecyclerView.  For situations where the MoPub ad adapter doesn’t work in your view or if you wish to avoid wrapping your original adapter, you can use MoPubStreamAdPlacer directly instead.
 
Manual Integration
The Manual approach is suitable for where the native ad placement is a single view, or in a content stream but when specific flexibility cannot be fulfilled by using the Ad Placer approach. With this integration, you may use MoPubNative class to request and load ads. SDK provides AdapterHelper to get a pre-populated view containing the rendered ad content and required tracking events, which allows you to easily add the ad view into your parent view. However, publishers have to manually handle ad requests, ad expiring and cases where there is no fill. 

Custom Manual Integration 
The Custom Manual approach gives publishers the ability to extract ad assets and render them manually. This approach provides an additional degree of customization but also complexity, useful for use cases where more control over ad assets or ad view is needed. Same as Manual approach, with this integration, publishers have to manually handle ad requests, ad expiring and cases where there is no fill. 
Please do note as this is a customized approach, MoPub may not able to render fully technical support.


Choose the right integration type by Ad Placement
The first step to determine which integration type to start with is understanding how you would like to place the native ad in the app. 

In-Feed ad view 

Integration type consideration: Ad Placer > Manual > Custom Manual

To place native ad in scrollable content feed, the recommended integration is to use Ad Placer approach. For specific case, you might consider to use Manual or Custom Manual approaches to request few single ad views and inject them into your own layout to achieve the same effect.     

List or Recycler View
Custom Stream



Single ad view 

Integration type consideration: Manual > Custom Manual

To place native ad in a single ad slot, which is like where normally 300x250 banner ad is placed, our recommendation is to use Manual integration.      

Single Ad View

   



Choose the right integration type according ad request 
The second step to determine which integration type to start with is understanding how you would like to request the native ad in your app. 
1. Request ad in current Activity
Integration type consideration: Ad Placer > Manual > Custom Manual
2. Request ad in AsyncTask
What: To request ads asynchronously and not slow down performance.
How: An AsyncTask can be its own class, or can be bundled within an Activity. It has three stages, of which the second stage performs work away from the main thread. This time away from the main thread can be used for intensive tasks. Publishers just need to surface back to the main thread when then instantiate their MoPubNative object. To request subsequent ads, sequentially rerun the AsyncTask.
Helpful for: Publishers who are performance-minded, and have robust apps. Ideal for "Manual" and "Custom Manual".
Integration type consideration: Manual > Custom Manual


3. Request ad in extended Application Class
What: To have a global ad loader class, accessible from everywhere inside the app.
How: Code inside the Application class is the first to run on app launches, and can run outside an Activity via a global Context. In this sample, the ad is only requested once per app launch. To request another ad, terminate the app and relaunch it. 
Helpful for: Publishers who want to request ads outside of an Activity. Ideal for "Manual" and "Custom Manual". 
Integration type consideration: Manual > Custom Manual






