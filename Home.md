Please follow this document to integrate LemmaSDK into your android application.

## Prerequisites
* Android Studio Version 3.2.0 or higher.
* Target Android API level 19 or higher
* Lemma ad unit information:
  - `publisher_id_string` : This is the lemma partner identifier using which the LemmaSDK can authenticate and get the ads.
  - `ad_unit_id_string`: This will be used to identify the device where the partner is running this application;To get this 
    information please contact lemma sales/support team at support@lemmatechnologies.com 
   For Test Ads Use Publisher ID:169 ,  Ad-Unit id:10910 

## Dependencies
#### Add dependencies in Apps gradle file
```
repositories {
    mavenCentral()
    maven {
        url "https://jitpack.io"
    }
}

dependencies {
    implementation 'com.squareup.okhttp3:okhttp:3.11.0'
    implementation 'com.liulishuo.filedownloader:library:1.7.5'
    implementation 'com.squareup.picasso:picasso:2.5.2'
    implementation 'com.google.code.gson:gson:2.8.5'
}
``` 
#### Add permissions in your apps `AndroidManifest.xml` file.
```
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
```
## Downloads
Download SDK archive from [Lemma Ads SDK AAR](https://github.com/lemmamedia/lemma-pdooh-sdk/blob/master/lemmasdk/lemmasdk.aar) & integrate this in your Android project.

_Older releases can be found at release page: [Releases](https://github.com/lemmamedia/lemma-pdooh-sdk/releases)_

<!---## Using LemmaSDK API
Refer to [Using LemmaSDK API](./Using-LemmaSDK-API) for detailed steps to follow in your application code. -->

Initialization of LemmaSDK library
LemmaSDK needs to have SD cards write permission for a better user experience; LemmaSDK pre-downloads the ads and plays them from local storage. 

## Integration
Sample Java Code:  

#### Activity code
```
protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.adload_activity);
       getWindow().getDecorView().setSystemUiVisibility(
                View.SYSTEM_UI_FLAG_LAYOUT_STABLE
                        | View.SYSTEM_UI_FLAG_LAYOUT_HIDE_NAVIGATION
                        | View.SYSTEM_UI_FLAG_LAYOUT_FULLSCREEN
                        | View.SYSTEM_UI_FLAG_HIDE_NAVIGATION // hide nav bar
                        | View.SYSTEM_UI_FLAG_FULLSCREEN // hide status bar
                        | View.SYSTEM_UI_FLAG_IMMERSIVE);
        prefetchBtn = (Button) findViewById(R.id.prefetch);
        prefetchBtn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                Log.d(TAG,"prefetch click...");
                    checkPermissionAndLoadAd();        
            }
        });

        showBtn = (Button) findViewById(R.id.show);
        showBtn.setVisibility(View.INVISIBLE);

        showBtn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                Log.d(TAG,"showBtn click...");
sharedVideoManagerInstance = LMWSharedVideoManager.getInstance();
                renderAd(sharedVideoManagerInstance)
            }
        });
    }
```
#### Check and Grant Permissions
```
    public void checkPermissionAndLoadAd() {
        String listPermissionsNeeded[] = {Manifest.permission.WRITE_EXTERNAL_STORAGE,
                Manifest.permission.ACCESS_COARSE_LOCATION};

        if (ContextCompat.checkSelfPermission(this, listPermissionsNeeded[0]) == PackageManager.PERMISSION_GRANTED
                && ContextCompat.checkSelfPermission(this, listPermissionsNeeded[1]) == PackageManager.PERMISSION_GRANTED) {
            loadAd();
        } else {
            ActivityCompat.requestPermissions(this, listPermissionsNeeded, REQUEST_ID_MULTIPLE_PERMISSIONS);
        }
    }
```
#### Initialize LemmaSDK
``` 
    private void loadAd() {

       LemmaWSDK.init(this, new LemmaSDKImpl.SDKInitListener() {
            @Override
            public void onInit() {
                String version = LemmaWSDK.getVersion();
                prefetchAd();
            }
        });
    }
```

#### To use internal storage paas true flag while initialiazing  LemmaSDK (For android 12 and above)
```
 private void loadAd() {
        // to use  internal storage  set flag as true 
       LemmaWSDK.init(this, true,new LemmaSDKImpl.SDKInitListener() {
            @Override
            public void onInit() {
                String version = LemmaWSDK.getVersion();
                prefetchAd();
            }
        });
    }

    private void prefetchAd(){

    final LMWSharedVideoManager sharedVideoManager = LMWSharedVideoManager.getInstance();
   
       LMWConfig config = new LMWConfig();

        //Set publisher ID and Ad-Unit id
       LMWAdRequest adRequest = new LMWAdRequest("1", "7342");

        //To set the Server end Point
        adRequest.setAdServerBaseURL("http://lemmamedia.com/lemma/servad");
       
       
        config.setExecuteImpressionInWebContainer(true);

        //it will try to retry the content from server if there is no-content available
        sharedVideoManager.setRetryCount(2);

       sharedVideoManager.prepare(this,adRequest, config);
        sharedVideoManager.prefetch(new LMSharedVideoManagerPrefetchCallback() {
            @Override
            public void onSuccess() {
                showBtn.setVisibility(View.VISIBLE);
            }

            @Override
            public void onFailure() {
                // Called after retry count exhausts
                Log.d("No-content","No-content");
            }
        });
    } 
}
```

////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
In the above sample code

* LMWSharedVideoManager.getInstance();:  It creates a singleton instance.  
   which can be used in multiple activities

* adRequest : Valid LMAdRequest object having publisher_id_string and ad_unit_id_string.
 
* LMWSharedVideoManagerPrefetchCallback : Class object which implements `LMSharedVideoManagerPrefetchCallback` abstract class methods

* publisher_id_string : Valid publisher id string shared by Lemma

* ad_unit_id_string : Valid ad unit id id string shared by Lemma

* prepare: It will create ad request for advertisement .

* prefetch : It will download the Advertisment content in Background.

* setRetryCount : It will set the retry count ad request if server fails to server content.

*setPrefetchNextLoop : By default value is false if API value set true than it will download advertisement 
 while playing current loop.



 Interact with LemmaSDK  listener methods

Success Call Back:

public void Success() {
   // Log Error
}

:Above callback is invoked by SDK when the Ad manager ready to play or process the ad.

Error call back:

public void onFailure() {
   // Log Error
}

:Above callback is invoked by SDK when the Ad manager fails to play or process the ad or there is no content.

Ad event call back:
@Override
public void onAdEvent(AD_EVENT event) {
    switch (event) {
        case AD_LOADED:
           sharedVideoManagerInstance.startAd();
            break;
        case AD_LOOP_COMPLETED:
                     Log.d("AD_LOOP_COMPLETED","AD_LOOP_COMPLETED");
                  sharedVideoManagerInstance.destroySharedInstance();
            break;
        default:
            break;
    }
}

The above callback is invoked by SDK on various Ad events. Below table has detailed lists of Ad events. the Application code can implement the behavior required for each Ad Event; Some of these events are optional to implement;

| Event  | Description |
| ------------- | ------------- |
| AD_LOADED  | Ad has Loaded and ready to be played|
| AD_STARTED  | Ad has started playing  |
| AD_FIRST_QUARTILE  | Ad has completed 25% of its content |
| AD_MID_POINT  | Ad has completed 50% of its content |
| AD_THIRD_QUARTILE  | Ad has completed 75% of its content |
| AD_COMPLETED  | Ad has completed 100% of its content |
| AD_LOOP_COMPLETED  | Ad has completed whole ad loop |

Get statistics of running ad loop:

| Method| Description |
| ------------- | ------------- |
| sharedVideoManager.getCurrentAdLoopStat().getCurrentAdIndex()  | Returns index of current ad in ad loop |
| sharedVideoManager.getCurrentAdLoopStat().getCurrentAdLoopLength()| Returns length of current ad loop |
|mVAdManager.getCurrentAdLoopStat().getCurrentAdCreativeName() | Returns the current playing Creative Name|
|sharedVideoManager.getCurrentAdLoopStat().getCurrentAdDuration() | Returns the Current ad duration in second |

Example:

Log.i(TAG, "" + sharedVideoManager.getCurrentAdLoopStat());

Video manager cleanup:
When `sharedVideoManager.startAd();` called, SDK will start playing ads on ViewGroup region provided by host application. To stop ads playing call `   sharedVideoManager.destroySharedInstance();` for cleanup.
After this you should not call any method on `sharedVideoManager`. If you want to show ads from SDK again you have to create new 'LMVideoAdManager' instance.

Example:

  sharedVideoManager.destroySharedInstance();

API DETAILS:

Configure SDK to play previously downloaded ad loop 
To enalble, this feature create an instance of `LMConfig` and set `playLastSavedLoop` to true and pass it to LMVideoAdManager constructor.

Example:
                LMConfig config = new LMConfig();
                config.setPlayLastSavedLoop(true);
> By default this will be in disabled state.


//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
This will set the retry ad request count to server in case of ad Request fail. 

Example:
               sharedVideoManager.setRetryCount(4);

//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
This will help to start the  downloading new  content for next loop cycle in background and keep queue ready to serve next loop

Example:
           sharedVideoManager.setPrefetchNextLoop(true);

>By default this will be in disabled state and Default Value is False.
//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
 Change the Server End point 

Example:
adRequest.setAdServerBaseURL("http://sandbox.lemmatechnologies.com/lemma/servad");
////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
Set The TimeZone

Example:
adRequest.setTimeZone(TimeZone.getTimeZone("Asia/Kolkata"));