# Google Maps for Android

## setup via google maps platform (prefered)

#### setup google play services
1. add whatever services you want into the app.gradle file

```
dependencies {
    implementation 'com.google.android.gms:play-services-maps:16.0.0'
}
```
2. add the following and AndroidManifest.xml

```
<meta-data
    android:name="com.google.android.gms.version"
    android:value="@integer/google_play_services_version" />
```

#### get an api key for your app from google
1. create a project on google cloud platofrms and generate an api key from google 
2. in the google cloud platforms console verify that the correct apis are enabled in your project
3. in order to link the api key to your app you need to add the following code to your project

```
// place this in your res > values > strings.xml
<string name="Google_API_Key"> API KEY HERE </string>

//place this in your AndroidManifest.xml nested in <application>
<meta-data
    android:name="com.google.android.geo.API_KEY"
    android:value="@string/Google_API_KEY"/>
```

4. optionally you can set up restrictions on your api keys in google cloud services > apis and services > apis

#### assign permissions for the application 
1. add the following to AndroidManifest.xml

```
// Open GL
<uses-feature
    android:glEsVersion="0x00020000"
    android:required="true"/>

//Backwards compatibitliy. this one must be nested in <application> 
<uses-library
    android:name="org.apache.http.legacy"
    android:required="false" /> 

//backwards compatibility for storage
<uses-permission
        android:name="android.permission.WRITE_EXTERNAL_STORAGE" />

//gps permisions
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
```

## creating maps activity via android studio ui
1. create your project
2. if you chose google maps activity skip to 3, otherwise go app.java and right click on your package > new > google > maps activity
3. add the following to your manifest if targeting older androids

```
<uses-library
      android:name="org.apache.http.legacy"
      android:required="false" />
```
This method is not preferred because what happens is that android studio auto modifies your manifest and gradle files and if the versions of the libraries differ from ones you had implemented before this point then it causes all sorts of trouble and can be challenging to debug unless you know what you are looking for. 