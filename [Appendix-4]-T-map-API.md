Using the open [T map API](http://tmapapi.sktelecom.com/index.html), various services based on map can be created.
In addition to T map open API, various functions such as route guidance, address search, name (POI) search, space search, and real-time traffic information search are provided.
Based on the Restful API.

# 1 Install
1. [Register to SK Open API] to get API key
2. Download T map library(.jar format)
3. Copy .jar file into /libs in your Android project directory and add .jar file as a library
4. Add this statement to <AndroidManifest.xml>
``` 
<uses-permission android:name="android.permission.INTERNET"></uses-permission>
```
5. To authenticate with appKey in SDK, use this statment
```
TMapView tmapview = new TMapView(this);
tmapview.setSKTMapApiKey("APPKEY_INPUT");
```


