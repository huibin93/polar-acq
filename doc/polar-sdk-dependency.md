# Polar SDK Dependency Strategy

## Short Answer

Use the official Polar BLE SDK as a Gradle dependency.

For normal development, prefer JitPack:

```gradle
repositories {
    google()
    mavenCentral()
    maven { url "https://jitpack.io" }
}

dependencies {
    implementation "com.github.polarofficial:polar-ble-sdk:8.1.0"
    implementation "org.jetbrains.kotlinx:kotlinx-coroutines-core:1.10.2"
    implementation "org.jetbrains.kotlinx:kotlinx-coroutines-android:1.10.2"
    implementation "org.jetbrains.kotlinx:kotlinx-coroutines-rx3:1.10.2"
}
```

This lets Android Studio and Gradle resolve the SDK like a normal library.

## Where Should The SDK Live?

Recommended layout:

```text
polar-acq-android/
  app/
  doc/
  third_party/
```

The `third_party/` directory is optional. It is useful for local experiments, but
the app should not depend on it by default.

Recommended default:

- Do not commit the full `polar-ble-sdk` repository into this repository.
- Depend on `com.github.polarofficial:polar-ble-sdk:<version>` from JitPack.
- Keep the cloned SDK repository outside the app repo, for reference only.

Current local reference checkout:

```text
D:\01\PolarACQ\polar-ble-sdk
```

Current app repo:

```text
D:\01\PolarACQ\polar-acq-android
```

## Option A: JitPack Dependency

This is the cleanest option.

Pros:

- Android Studio recognizes it as a normal Gradle dependency.
- No large third-party source tree in our repo.
- Transitive dependencies are resolved through Gradle metadata.
- Easy to upgrade by changing one version string.

Cons:

- Requires network access during dependency resolution.
- Build reproducibility depends on the referenced SDK version remaining available.

Use this for the main app.

## Option B: Local AAR

The Polar example includes an AAR:

```text
D:\01\PolarACQ\polar-ble-sdk\examples\example-android\polar-sensor-data-collector\polarBleSdk\polar-ble-sdk.aar
```

If we need fully offline builds, copy that file to:

```text
polar-acq-android/app/libs/polar-ble-sdk.aar
```

Then add:

```gradle
dependencies {
    implementation files("libs/polar-ble-sdk.aar")
}
```

Important: a local AAR does not reliably pull transitive dependencies. If using
this option, also declare the dependencies used by the SDK, including coroutines,
protobuf, Retrofit/Gson, commons-io, AndroidX core/annotation, and FlatBuffers.

Use this only when offline builds are required.

## Option C: Git Submodule Or Local Source Module

If we need to inspect or patch the SDK locally, add the SDK as a submodule:

```text
polar-acq-android/third_party/polar-ble-sdk
```

Then wire the Android library module from:

```text
third_party/polar-ble-sdk/sources/Android/android-communications/library
```

This is useful for SDK debugging, but it makes the Gradle setup more fragile. It
also increases repository complexity.

Use this only if we need to modify or instrument the SDK itself.

## Recommended Decision

For this project:

1. Use JitPack as the default dependency path.
2. Keep `D:\01\PolarACQ\polar-ble-sdk` as a local reference checkout only.
3. Add `app/libs/polar-ble-sdk.aar` later only if offline builds are required.
4. Add `third_party/polar-ble-sdk` later only if SDK source debugging becomes
   necessary.

## Gradle Notes

The current Polar SDK source uses Android Gradle Plugin 8.x, Kotlin 2.1.x, Java
21, and Android minSdk 26 in the library build. Our app should align with those
requirements unless there is a strong reason to support older Android versions.

Recommended starting values:

```gradle
android {
    namespace "com.polaracq.collector"
    compileSdk 35

    defaultConfig {
        applicationId "com.polaracq.collector"
        minSdk 26
        targetSdk 35
    }

    compileOptions {
        sourceCompatibility JavaVersion.VERSION_21
        targetCompatibility JavaVersion.VERSION_21
    }

    kotlinOptions {
        jvmTarget = "21"
    }
}
```

