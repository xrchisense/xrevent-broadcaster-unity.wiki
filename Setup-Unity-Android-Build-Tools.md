## Prerequisites

* Unity 2020.3.22f1


## Setting up Unity
1. Create URP Project in Unity Hub.
2. Switch Build Platform to Android.
3. Change Player Settings:
* Color Space: Linear
* Remove all Graphics APIs except 'OpenGLES3'. Check 'Require ES3.1' and 'Require ES3.1+AEP'. This will add the Android Extension Pack (AEP).
* Set 'Minimum API Level' to 25
* Set Scripting Backend to IL2CPP.
4. Add 'Android Logcat' Package from the Unity Package Reristry using the Package Manager from Unity.
5.

