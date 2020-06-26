Using the open [T map API](http://tmapapi.sktelecom.com/index.html), various services based on map can be created.
In addition to T map open API, various functions such as route guidance, address search, name (POI) search, space search, and real-time traffic information search are provided.
Based on the Restful API.

Official documents available [here](http://tmapapi.sktelecom.com/main.html#android/docs/androidDoc.TMapView).

# Install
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


# Documents
### Creating maps
Create and add TMapView objects to Layout to simplify the implementation of the map screen.
xml:
```
<android.widget.LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    tools:context="com.skt.tmapsample.tmapview.MapDraw">
    <LinearLayout
        android:id="@+id/linearLayoutTmap"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:orientation="vertical">
    </LinearLayout>
</android.widget.LinearLayout>
```
java:
```
LinearLayout linearLayoutTmap = (LinearLayout)findViewById(R.id.linearLayoutTmap);
TMapView tMapView = new TMapView(this);

tMapView.setSKTMapApiKey( "발급받은키(appKey)" );
linearLayoutTmap.addView( tMapView );
```

### Setting center point and marker
java
```
// Center point
tMapView.setCenterPoint(126.988205, 37.551135);

// Marker
TMapMarkerItem markerItem1 = new TMapMarkerItem();
markerItem1.setTMapPoint( TMapPoint(37.570841, 126.985302) ); // Set coordinate
markerItem1.setName("SKT Tower"); // Marker Title
tMapView.addMarkerItem("markerItem1", markerItem1); // Place Marker on Map
```

### Draw route on map
After you obtain a path using the findPathData function of the TMapData object, you can use TMapPolyLine to draw the path easily.
java
```
TMapPoint tMapPointStart = new TMapPoint(37.570841, 126.985302); // Starting Point
TMapPoint tMapPointEnd = new TMapPoint(37.551135, 126.988205); // Ending Point

try {
    TMapPolyLine tMapPolyLine = new TMapData().findPathData(tMapPointStart, tMapPointEnd);
    tMapPolyLine.setLineColor(Color.BLUE);
    tMapPolyLine.setLineWidth(2);
    tMapView.addTMapPolyLine("Line1", tMapPolyLine);
    
}catch(Exception e) {
    e.printStackTrace();
}

```
### Link With T Map Application

```
TMapTapi tmaptapi = new TMapTapi(this);

HashMap pathInfo = new HashMap();
                pathInfo.put("rGoName", nameList[0]);
                pathInfo.put("rGoX", String.valueOf(lngList[0]));
                pathInfo.put("rGoY", String.valueOf(latList[0]));

tmaptapi.invokeRoute(pathInfo);
```