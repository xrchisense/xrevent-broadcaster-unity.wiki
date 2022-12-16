## Contents
...

## Abstract
...

## Background
To display the live video stream XRevent Broadcaster uses the GeckoView browser API. Ian Philips created an early example of an Unity implementation publised at [[1]](https://github.com/IanPhilips/UnityOculusAndroidVRBrowser), we used. From a technical view the GeckoView browser uses internally googles [ExoPlayer2](https://github.com/google/ExoPlayer/tree/r2.15.0) API, which is the media player also used by AVpro a professional streaming solution for Unity.<br/> 
Currently it seems Mozilla jumped onto a another, from scratch, browser engine development called [Servo browser engine](https://github.com/servo/servo), which is a 64-bit only development. In future the XRevent Broadcaster may follow that route.

## Alternative Solutions
GStreamer Bind <br/>
Unity WebRTC (https://docs.unity3d.com/Packages/com.unity.webrtc@2.4/manual/requirements.html) <br/>
Android/ Unity WebView <br/>



## Oculus, Oculus2 Technology Stack
![Diagram of the technology stack for the GeckoDemo](https://github.com/xrchisense/xrevent-broadcaster-unity/blob/main/Documentation/Images/GeckoTechStack.png)

The diagram above roughly shows the technology stack available on Oculus 2 devices. 


#### JVM Layer
[ExoPlayer2 API](https://github.com/google/ExoPlayer/tree/r2.15.0)<br/>
[ExoPlayer API](https://exoplayer.dev/rtsp.html) <br/>
Android Media Player API <br/>

#### C/C++ Layer
[FFmpeg Bind](http://giganeo.com/2017/10/29/ffmpeg-unity-bind/)

## GeckoView Architecture
[GeckoView Architecture](https://firefox-source-docs.mozilla.org/mobile/android/geckoview/contributor/geckoview-architecture.html)

## Getting the image from GeckoView to Unity
android.view.Surface > FBO > OES

![Image of the Texture Pipeline](https://github.com/xrchisense/xrevent-broadcaster-unity/blob/main/Documentation/Images/GeckoRenderingOverview.png)

