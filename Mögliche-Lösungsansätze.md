## Übersicht
...

## eher HLS
[ExoPlayer API](https://exoplayer.dev/rtsp.html) <br/>
Android Media Player API <br/>
[FFmpeg Bind](http://giganeo.com/2017/10/29/ffmpeg-unity-bind/)

**Kein Lösungsansatz für Quest, Quest2** <br/>
[VRChat Ansatz:](https://docs.vrchat.com/docs/video-players) Nutzt AVPro mit Link Resolver für [whitelisted](https://docs.vrchat.com/docs/www-whitelist) Services wie z.B. Youtube, Twitch, etc. **Frage**: Warum geht der Link Resolver nicht für Quest????? Es gibt wohl Workarounds ([1](https://ask.vrchat.com/t/protv-by-architechanon-usage-guides-and-walkthroughs/7029/11), [2](https://streamlink.github.io/)), die fragwürdig sind.

## eher WebRTC
GStreamer can be used for creating WebRTC streams to an e.g. SFU.

GStreamer Bind <br/>
Unity WebRTC (https://docs.unity3d.com/Packages/com.unity.webrtc@2.4/manual/requirements.html) <br/>
Jitsi Meet (https://jitsi.github.io/handbook/docs/dev-guide/dev-guide-mobile-jitsi-meet, https://github.com/avstack/jitsi-meet-unity-demo, https://github.com/avstack/gst-meet, https://github.com/mrayy/mrayGStreamerUnity, https://community.jitsi.org/t/gst-meet-connecting-native-code-including-unity-to-jitsi-meet-status-update/117094, https://github.com/linh-nh/gstreamer-jitsi-meet,  https://www.youtube.com/watch?v=AlmOvYJzIoI)

## eher Beides
Unity WebView <br/>
GeckoView browser engine ([1](https://github.com/IanPhilips/UnityOculusAndroidVRBrowser), 2, 3, ...) The Geckoview browser uses internally googles [exoplayer2](https://github.com/google/ExoPlayer/tree/r2.15.0) api.<br/>
[Servo browser engine](https://github.com/servo/servo)

# Network Infrastructure
https://docs.openvidu.io/en/2.24.0/deployment/ce/on-premises/



# Using GeckoView for data ingest

## Getting the image from GeckoView to Unity
android.view.Surface > FBO > OES

![Image of the Texture Pipeline](https://github.com/xrchisense/xrevent-broadcaster-unity/blob/main/Documentation/Images/GeckoRenderingOverview.png)

