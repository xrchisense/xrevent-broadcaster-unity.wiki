## Contents

## Abstract
...



## Simple Network Overview
![Simple diagram of the streaming architecture](https://github.com/xrchisense/xrevent-broadcaster-unity/blob/main/Documentation/Images/StreamOverview.png)


## More Detailed Overview
![More detailed diagram of the streaming architecture](https://github.com/xrchisense/xrevent-broadcaster-unity/blob/main/Documentation/Images/StreamOverviewDetail.png)

## Alternatives
In order to play video content the XRevent Broadcaster is essentially a web browser in Unity that displays a Java Script based WebRTC Video Player. In this prototype, the Mozilla GeckoView wrapper is used. It wraps Gecko the wbengine (also used by Firefox) to make ist useable for Android.
Currently GeckoView is Android specific and can not run on other Platforms such as PC, Mac or Linux. However, we came across browser implementations, which might be useful for extending to these Platforms:
* Servo
* Wolvic
