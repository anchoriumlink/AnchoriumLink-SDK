# 🧭 AnchoriumLink SDK Integration Guide

This document provides a step-by-step guide to integrate and use the `AnchoriumLinkSDK` in your Android application.

---

## ✅ 1. Setup Google Cloud Platform (GCP)

### Step 1: Enable ARCore API
- Go to [Google Cloud Console](https://console.cloud.google.com/)
- Navigate to **"APIs & Services" > "Enable APIs and Services"**
- Search for **ARCore API** and click **Enable**

### Step 2: Create OAuth Credentials
- In the Cloud Console, go to **"APIs & Services" > "Credentials"**
- Click **"Create Credentials" > "OAuth Client ID"**
- Select **Application Type** (usually *Android*)
- Provide necessary package details and SHA-1 key

---

## ✅ 2. Android Manifest Setup

Inside your app's `AndroidManifest.xml`, add the following meta-data inside the `<application>` tag:

```xml
<application
    ...>

    <!-- Enable ARCore & Cloud Anchor support -->
    <meta-data
        android:name="com.google.ar.core"
        android:value="required" />
    <meta-data
        android:name="com.google.ar.core.cloud_anchor_application_mode"
        android:value="enabled" />

</application>
```

---

## ✅ 3. Add SDK Dependencies

### In `build.gradle.kts` (app-level):

```kotlin
dependencies {
    implementation(files("libs/app-release.aar"))
    coreLibraryDesugaring(libs.desugarJdkLibsNio)
    implementation("com.google.android.material:material:1.11.0")
    implementation(libs.play.services.auth)
    implementation(libs.arCore)
    implementation(libs.bundles.filament)
    implementation(libs.arrowFx)
}
```

### In `libs.versions.toml`:

```toml
[libraries]
arCore = { module = "com.google.ar:core", version.ref = "arCore" }
arrowFx = { module = "io.arrow-kt:arrow-fx", version.ref = "arrowFx" }
desugarJdkLibsNio = { group = "com.android.tools", name = "desugar_jdk_libs_nio", version.ref = "desugarJdkLibs" }
play-services-auth = { module = "com.google.android.gms:play-services-auth", version = "21.3.0" }

[bundles]
filament = [
    "filament-android",
    "filament-utils-android",
    "gltfio-android"
]

filament-android = { module = "com.google.android.filament:filament-android", version.ref = "filamentAndroid" }
filament-utils-android = { module = "com.google.android.filament:filament-utils-android", version.ref = "filamentAndroid" }
gltfio-android = { module = "com.google.android.filament:gltfio-android", version.ref = "filamentAndroid" }

[versions]
desugarJdkLibs = "2.0.4"
arCore = "1.48.0"
filamentAndroid = "1.49.3"
arrowFx = "0.12.1"
```

> 📁 Also, make sure to place the `.aar` SDK file in the `app/libs/` directory.

---

## ✅ 4. Initialize the SDK

### Step 1: Declare in `MainActivity.kt`:

```kotlin
private lateinit var surfaceView: SurfaceView
private var sdk = AnchoriumLinkSDKImp()
```

### Step 2: Add `onConfigurationChanged`:

```kotlin
override fun onConfigurationChanged(newConfig: Configuration) {
    super.onConfigurationChanged(newConfig)
    sdk.onConfigurationChanged(newConfig)
}
```

### Step 3: Initialize SDK after UI is ready:

```kotlin
surfaceView = SurfaceView(this)

LaunchedEffect(Unit) {
    sdk.initialize(
        context = this@MainActivity,
        surfaceView = surfaceView,
        lifecycleOwner = this@MainActivity
    )
}
```

---

## ✅ 5. Host an Anchor

### Step 1: Enable touch listener to detect taps:

```kotlin
sdk.setOnTouchListener { view, motionEvent ->
    // optional: handle gesture
}
```

### Step 2: Host an anchor:

```kotlin
sdk.hostAnchor { id, success ->
    if (success && id != null) {
        Toast.makeText(this, "Anchor hosted successfully!\nID: $id", Toast.LENGTH_LONG).show()
    } else {
        Toast.makeText(this, "Failed to host anchor", Toast.LENGTH_SHORT).show()
    }
}
```

---

## ✅ 6. Plot Setup and Execution

### Step 1: Define the plot:

```kotlin
sdk.setPlot(
    ARPlot(
        listOf(
            ARSequence(
                animationIndex = 2,
                rotationDirection = TurnDirection.FACE_CAMERA,
                audioAssetPath = "sounds/reception.mp3"
            )
        )
    )
)
```

### Step 2: Run the plot using a Cloud Anchor ID:

```kotlin
sdk.runPlot(anchorId = "ua-3b174ad8d61d5680e29f1c1574fc874e")
```

---

## 📌 Notes

- Make sure the audio files referenced in `ARSequence` exist under `assets/sounds/`.
- Always request camera and storage permissions if your app targets Android 10+.
- If you face `MediaPlayer` or `ARCore` issues, verify AR services are installed on the device.

