| Name | used by | Description | License | Issues | Opportunities | Evaluated  |  |
|------|---------|-------------|---------|--------|--|--|--|
|  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |
| [Jitsi Video Bridge](https://jitsi.org/jitsi-videobridge/) | Jitsi, CCC |  |  |  |  |  |  |
| [jitsi-meet](https://github.com/jitsi/jitsi-meet) | Jitsi | jitsi-meet is the full (default) jitsi web/mobile client. |  | The repo is huge and to modify it you not only need a lot of dependencies but also linux. Additionaly the [documentation](https://jitsi.github.io/handbook/docs/dev-guide/dev-guide-web) is abysmal. The only [well written tutorial](https://community.jitsi.org/t/how-to-how-to-build-jitsi-meet-from-source-a-developers-guide/75422) is community-made but only covers developing with a self hosted Server.|  |  |  |
|  |  |  |  |  |  |  |  |
| [Janus](https://janus.conf.meetecho.com/) | formally used by Mozilla |  |  |  |  |  |  |
| [ION-SFU](https://github.com/pion/ion-sfu) | Seems like a good middle ground beteween MediaSoup and Galene. |  |  | written in GO  |  |  |  |
| MediaSoup  | BigBlueButton, [Mozilla Hubs](https://hubs.mozilla.com/docs/system-overview.html)| Low-Level Video WebRTC API |  |  Very Low-Level API, **NPM Import of the package only possible on Linux/Mac!**, rather for projects starting from scratch  | everything seems possible  | [yes](https://github.com/xrchisense/xrevent-broadcaster-unity/wiki/SFU-Overview#mediasuop)|  |
|  |  |  |  |  |  |  |  |
| [Galène](https://galene.org/) | Universities | Very easy to [deploy](https://galene.org/INSTALL.html) Video Chat application  |  | disconnects during calls, in the test instance no possibilities to change anything, written in GO  |  |  |  |

## Jitsi:

Jitsi can be customized in two ways:

#### 1. Customizing [jitsi-meet:](https://github.com/jitsi/jitsi-meet)

Dev-guide: https://jitsi.github.io/handbook/docs/dev-guide/dev-guide-web

jitsi-meet is the full (default) jitsi web/mobile client. The repo is huge and to modify it you not only need a lot of dependencies but also linux.... 

Additionaly the documentaion is abysmal.. The only well written Tutorial is community-made but only covers developing with a self hosted Server. Find it [here](https://community.jitsi.org/t/how-to-how-to-build-jitsi-meet-from-source-a-developers-guide/75422 "here").

#### 2. Using [lib-jitsi-meet:](https://github.com/jitsi/lib-jitsi-meet)

[lib-jitsi-meet](https://github.com/jitsi/lib-jitsi-meet) is a "low-level" api to use jitsi in a self made projects, similar to mediasoup.

Documentation is ONE Page: https://jitsi.github.io/handbook/docs/dev-guide/dev-guide-ljm-api plus ONE example [(here)](https://github.com/jitsi/lib-jitsi-meet/tree/master/doc/example) , which does not launch without some changes....

Connection with audio and Video is a lot easier than with mediasoup. A "working" Instance can be found in this repo [(here)](https://github.com/xrchisense/xrevent-broadcaster-unity/tree/Jitsi-Lib). With such a weak documentation could not figure out how to make a Device-Selector, how to control resolution or codecs or how to properly disconnect. 

CONS: Weak documentation

TODO: Figure out if/how to make a Device-Selector, how to control resolution or codecs or how to properly disconnect.

## Galene:

Very easy first "setup":

https://galene.org/INSTALL.html

In this test instance no possibility to change anything.

Hurdle: written in GO.....

TODO: find the html/js that gets served and may be possible to adapt.

## Janus:

## ION.

Plus: Seems like a good middle ground beteween MediaSoup and Galene, but written in GO.

TODO: gather more information

## Mediasuop:

[Here](https://artemis.mt.haw-hamburg.de/xrchitecture/xrevent/xrevent-broadcaster/-/tree/mediasoup) is the Repo with the WIP-Files

Very Very Very low level API!. **NPM Import of the package only possible on Linux/Mac!**

Plus: everything seems possible

Hurdle: Very time-consuming to build most from scratch, had to install Linux.

TODO: Finish the setup of simple Streamer/Server/Client.
