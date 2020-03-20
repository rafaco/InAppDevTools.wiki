
# Compatibility
- minSdkVersion >= 16 (Jelly Bean)
- Minimum Gradle version: //TODO
- Android R ready!

# Setup

To start using InAppDevTools you have to add our plugin and our library to your project. You have to use the same version for both of them. ![Latest version](https://img.shields.io/maven-metadata/v/https/jcenter.bintray.com/es/rafaco/inappdevtools/support/maven-metadata.xml.svg?colorB=blue&label=latest-version&style=flat-square)

Go to your **root** module and open the **build.gradle** file:
1. Add our plugin to your `plugins` or add this closure right below `buildscript`. 
2. Add JitPack to `allprojects` `repositories` if you don't already have it.

```gradle
buidscript {...}

plugins {
    id "es.rafaco.inappdevtools" version "0.0.54" apply false
}

allprojects {
    repositories {
        maven { url "https://jitpack.io"}
    }
}
```

For the library you have to choose between `androidx` or `support` artefacts according to the Android libraries used in your project. `noop` artefact is also available.

| ArtifactId | Description |
|---|---|
|`support` | For legacy projects using Android Support libraries.|
|`androidx` | For modern projects using AndroidX libraries.|
|`noop` | No operational, for your release compilations. Compatible with AndroidX and Support projects.|

Go to your **app** module and open the **build.gradle** file: 
1. Apply our plugin
2. Ensure `targetCompatibility` with Java8 at least
3. Include our libraries in your `dependencies` list. 

```gradle
apply plugin: 'com.android.application'
apply plugin: 'es.rafaco.inappdevtools'

android {
    ...
    compileOptions {
        targetCompatibility JavaVersion.VERSION_1_8
    }
}
dependencies {
    debugImplementation 'es.rafaco.inappdevtools:androidx:0.0.54'
    //debugImplementation 'es.rafaco.inappdevtools:support:0.0.54'
    
    releaseImplementation 'es.rafaco.inappdevtools:noop:0.0.54'
}
```

For AndroidX we currently required Jetifier enabled. Check it on your **root** module in **gradle.properties** file:

```gradle
android.useAndroidX=true
android.enableJetifier=true
```

Ready to go. Just run a debug build and you will see our welcome dialog.