reference : https://developers.google.com/sceneform/develop/getting-started

## ARCore
// Introduction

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
> * **[Click](https://github.com/ChoiysApple/Location-based-AR-tourism/wiki/5.-API-Documentation)** (bottom document)


**4-2. Set build.gradle(app)**

```
apply plugin: 'com.google.ar.sceneform.plugin'

sceneform.asset('sampledata/models/andy.obj', // src asset path
                 'default',                    
                 'sampledata/models/andy.sfa', // .sfa path
                 'src/main/res/raw/andy') // .sfb path
```

**5. Set xml and java file**

**<HelloSceneformActivity.java>**

> **5.1 Create AR fragment and imageview object**

