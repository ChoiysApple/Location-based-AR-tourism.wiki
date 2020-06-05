## Firebase
// Introduction

## Add Firebase to your Android project
// Contents

## Using firebase data for maps

reference : https://firebase.google.com/docs/android/setup?hl=ko

![image](https://user-images.githubusercontent.com/44629736/83829690-6430d200-a71e-11ea-8078-41fd5804e0ae.png)

**<FirebasePost.java>**

1. Declare items to be imported from the database as variables, and initialize null.
```
public String addr1 = null, cat3 = null, contentid = null, contenttypeid = null,
    	    firstimage = null, firstimage2 = null, mapx = null, mapy = null,
    	    mlevel = null, tel = null, placeTitle = null;
```

2. Define the constructor.
```
public FirebasePost() { }

public FirebasePost(String addr1, String cat3, ..., String placeTitle) {
        this.addr1 = addr1;
        this.cat3 = cat3;
        ...
        this.placeTitle = placeTitle;
}
```

3. Define mapping method using hash map.
```
public Map<String, Object> toMap() {
        HashMap<String, Object> result = new HashMap<>();

        result.put("addr1", addr1);
        result.put("cat3", cat3);
        ...
        result.put("placeTitle", placeTitle);

        return result;
}
```


**<MyCallback.java>**

1. Define MyCallback interface.

```
public interface MyCallback {
    void onCallback(String value);
}
```



**<FirebaseRead.java>**

1. Create arraylist to store index and data
```
static ArrayList<String> arrayIndex =  new ArrayList<String>();
static ArrayList<String> arrayData = new ArrayList<String>();
```

2. Define ReadDB method. 
    This method references a database and stores the data as a String. Then split this and store it in the arraylist defined in #1.
    At this time, the parameter is a callback interface. (Asynchronous call)

```
public void ReadDB(final MyCallback myCallback) { ... }
```

> 2-1. Declare DatabaseReference variables.
> ```
> DatabaseReference database = FirebaseDatabase.getInstance().getReference();
> DatabaseReference ref = database.child("place_list"); // Database title

> 2-2. Create addValueEventListner for store the data.
       After getting data from the database, return it using callback.
> ```
> ref.addValueEventListener(new ValueEventListener() {
>            @Override
>            public void onDataChange(DataSnapshot dataSnapshot) {
>                    for(DataSnapshot postSnapshot : dataSnapshot.getChildren()) {
>                            String key = postSnapshot.getKey();
>                            FirebasePost get = postSnapshot.getValue(FirebasePost.class);
>                            String[] info = {get.mapy, get.mapx, get.placeTitle, get.addr1, get.firstimage};
>                            String result = info[0] + "," + info[1] + "," + info[2] + "," + info[3] + "," + info[4] + "," + key;
>                            arrayData.add(result);
>                            arrayIndex.add(key);
>                    
>                            myCallback.onCallback(result);
>                   }
>            }
>
>            @Override
>            public void onCancelled(DatabaseError databaseError) {
>                System.out.println("The read failed: " + databaseError.getCode());
>            }
>});


**<MapFragment.java>**


1. To display the data on the map, we create an asynctask.
```
private class task extends AsyncTask<Void, String, Void> {...}
```

2. In the task class, define Override methods.
```
@Override protected void onPreExecute() { }
@Override protected Void doInBackground(Void... params) { }
@Override protected void onProgressUpdate(String... values) { }
@Override protected void onPostExecute(Void aVoid) { }
```

> 2-1. doInBackground
>      Create a firebaseRead object, and store the data from the database through the oncallback method in a string value.
> ```
> FirebaseRead firebaseRead = new FirebaseRead();
> firebaseRead.ReadDB(new MyCallback() {
>         @Override
>         public void onCallback(String value) {
>                 publishProgress(value);
>         }
> });
> return null;

> 2-2. onProgressUpdate
>      Split the string value, and store the desired information in a variable.
> ```
> String[] mapValue = values[0].split(",");
> Double latitude = Double.valueOf(mapValue[0]);
> Double longitude = Double.valueOf(mapValue[1]);
> String msg = mapValue[2];
> 
> Then, in your map, process it using the imported data.

