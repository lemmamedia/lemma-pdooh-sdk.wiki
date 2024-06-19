Please follow this document to integrate LemmaSDK into your android application.

## Prerequisites
* Android Studio Version 3.2.0 or higher.
* Target Android API level 19 or higher
* Lemma ad unit information:
  - `publisher_id_string` : This is the lemma partner identifier using which the LemmaSDK can authenticate and get the ads.
  - `ad_unit_id_string`: This will be used to identify the device where the partner is running this application;To get this 
    information please contact lemma sales/support team at support@lemmatechnologies.com 
   For Test Ads Use Publisher ID:169 , Banner Ad-Unit id:14688 , Video Ad-Unit id:14687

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
Download SDK archive from [Lemma Ads SDK AAR](https://github.com/lmsdkdev/lemma-sdk-samples/blob/master/sampleapp/lemmaadssdk/lemmaadssdk.aar) & integrate this in your Android project.

_Older releases can be found at release page: [Releases](https://github.com/lmsdkdev/lemma-sdk-samples/releases)_

<!---## Using LemmaSDK API
Refer to [Using LemmaSDK API](./Using-LemmaSDK-API) for detailed steps to follow in your application code. -->