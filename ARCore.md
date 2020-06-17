Reference : https://developers.google.com/sceneform/develop/getting-started

## ARCore
ARCore is a software development kit developed by Google to create augmented reality applications. We used Android sdk, and among the features provided by ARCore, we used asset settings, plane finding, and augmented images.

**1. Asset setting and plane detection**

With ARCore's plane detection function, it automatically finds the plane to place the asset on the camera screen. When the plane is found, the sceneform library is used to place the 3d asset into the recognized plane, and when the user takes a picture, the photo is saved with the asset. This is included in the description of the use of the sceneform library on the Google Developer web page and in the documentation at the bottom of this wiki page.

**2. Augmented image**

ARCore provides a library that recognizes 2d images and converts them into 3d forms. However, since we would recognize the map image, we thought there was a limit to showing it in 3d, so we used a video fragment instead of a 3d image. Using this, it is possible to detect a pre-stored image and play a video linked to the image.

###
![image](https://user-images.githubusercontent.com/44629736/83740557-f76ff600-a691-11ea-841e-969053435a9d.png)

## Setting assets with ARCore Sceneform

**1. Set build.gradle(project) file - include Google Maven repository**

```
allprojects {
    repositories {
        google()
    }
}
```


**2. Set build.gradle(app) file**
```
defaultConfig {
        // Sceneform requires minSdkVersion >= 24.
        minSdkVersion 24
        …
}

dependencies {
    …
    implementation 'com.google.ar:core:1.15.0'
    implementation 'com.google.ar.sceneform.ux:sceneform-ux:1.15.0'
    implementation 'com.google.ar.sceneform:core:1.15.0'
    classpath 'com.google.ar.sceneform:plugin:1.15.0'
}
```

**3. Set AndroidManifest.xml**

```
<uses-permission android:name="android.permission.CAMERA" />
<uses-feature android:glEsVersion="0x00030000" android:required="true" />
<uses-feature android:name="android.hardware.camera.ar" />

<application>
    …
    <meta-data android:name="com.google.ar.core" android:value="required" />
</application>
```

**4. Import 3D assets and create renderables**

> **4-1. Import 3D assets**
> ```
> 1. Put the .fbx file in the sampledata/models directory
> 2. Right-click on the .fbx file to add
> 3. Select Import Sceneform Asset
> 4. Path setting for .sfa and .sfb
>    .sfa: default setting (in sampledata directory)
>    .sfb: set below src/main/res/raw
> ```
> ![image](https://user-images.githubusercontent.com/44629736/83625591-25403680-a5cf-11ea-8ed8-6e073e5f576d.png)

> **4-2. Set build.gradle(app)**
> ```
> apply plugin: 'com.google.ar.sceneform.plugin'
>
> sceneform.asset('sampledata/models/andy.obj', // src asset path
>                 'default',                    
>                 'sampledata/models/andy.sfa', // .sfa path
>                 'src/main/res/raw/andy') // .sfb path


**5. Set xml and java file**

**<HelloSceneformActivity.java>**

> **5.1 Create AR fragment and imageview object**
> ```
> arFragment = (ArFragment) getSupportFragmentManager().findFragmentById(R.id.ux_fragment);
>
> iv[0] = (ImageView) findViewById(R.id.andy); /* asset preview image */

> **5.2 Set arrayView**
> ```
> private void setArrayView() {
>        arrayView = iv; /* set imageview array */
> }

> **5.3 Set click listener**
> ```
> private void setClickListener() {
>        if(arrayView.length != 0) {
>            for (int i = 0; i < arrayView.length; i++) {
>                arrayView[i].setOnClickListener(this);
>            }
>        }
> }

> **5.4 Set up model**
> ```
> ModelRenderable andyRenderable;
> 
> ModelRenderable.builder()
>                .setSource(this, R.raw.andy)
>                .build()
>                .thenAccept(renderable -> andyRenderable = renderable)
>                .exceptionally(
>                        throwable -> {
>                            Toast toast =
>                                    Toast.makeText(this, "Unable to load renderable", Toast.LENGTH_LONG);
>                            toast.setGravity(Gravity.CENTER, 0, 0);
>                            toast.show();
>                            return null;
>                        });

> **5.5 Create model**
> ```
> int selected = 1;
>
> private void createModel(AnchorNode anchorNode, int selected) {
>        if (selected == 2) {
>            TransformableNode andy = new TransformableNode(arFragment.getTransformationSystem());
>            andy.setParent(anchorNode);
>            andy.setRenderable(andyRenderable);
>            andy.select();
>        }
>        …
> }

> **5.6 Set fragment listener**
> ```
> arFragment.setOnTapArPlaneListener(
>            (HitResult hitResult, Plane plane, MotionEvent motionEvent) -> {
>                 Anchor anchor = hitResult.createAnchor();
>                 AnchorNode anchorNode = new AnchorNode(anchor);
>                 anchorNode.setParent(arFragment.getArSceneView().getScene());
>
>                 createModel(anchorNode, selected);
>            });

> **5.7 ImageView onClick method - set selected number**
> ```
> @Override
> public void onClick(View view) {
>        if(view.getId() == R.id.andy)
>               selected = 2;
> ...
> }

**<activity_ux.xml>**
```
<fragment
      android:name="com.marchengraffiti.nearism.nearism.ar.WritingArFragment"
      android:id="@+id/ux_fragment"
      android:layout_width="match_parent"
      android:layout_height="match_parent"/>

<include layout="@layout/bottomsheet_ar"></include>
```

**<bottomsheet_ar.xml>**
```
<ImageView
      android:id="@+id/andy"
      android:layout_width="wrap_content"
      android:layout_height="wrap_content" />
```