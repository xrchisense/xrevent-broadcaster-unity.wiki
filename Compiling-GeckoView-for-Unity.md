# Prerequisites
[GeckoView Packages](https://maven.mozilla.org/maven2/?prefix=maven2/org/mozilla/geckoview/) <br/>
[GeckoView Source](https://searchfox.org/mozilla-central/source/mobile/android/geckoview)

## Notes
Unity does not support building the latest API Levels for Android. [Have a look for the supported APIs.](https://github.com/xrchisense/xrevent-broadcaster-unity/wiki/VR-Android-API-List#supported-android-sdk-versions-by-unity). As for Unity 2020.3.XX the Android Build Support would not be able to compile the most recent version of GeckoView (e.g. [108.XX](https://maven.mozilla.org/maven2/?prefix=maven2/org/mozilla/geckoview/geckoview-arm64-v8a/108.0.20221215175817/)). It only supports API Levels up to 30. That given, only GeckoView versions <= 90.XX can be compiled.
The geckoview-XXXXX-90.XX.aar would be the latest one could use without additional toolchain tweaks.