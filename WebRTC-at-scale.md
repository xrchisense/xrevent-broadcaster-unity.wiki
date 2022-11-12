## WebRTC Architecture in your Browser
The WebRTC architecture within your browser has tree main parts: Audio Enging, Video Engine and Transport.

![Diagram of WebRTC Architecture in your Browser](https://github.com/xrchisense/xrevent-broadcaster-unity/blob/main/Documentation/Images/webrtc-public-diagram-for-website.png) \
Source: [WebRTC.org Architecture](https://webrtc.github.io/webrtc-org/architecture/)

## WebRTC Transport Architecture on the Web
>> MORE DIAGRAM About the TURN STUN, ETC HERE <<

![Interaction Diagram WebRTC](https://github.com/xrchisense/xrevent-broadcaster-unity/blob/main/Documentation/Images/WebRTC02.png?raw=true)

[Coturn](https://github.com/coturn/coturn): Free open source implementation of TURN and STUN Server for VoIP media

## WebRTC Scaling Architecture 
### Components of the Broadcast Infrastructure 

**Load Balancer:** This node is the frontend for the viewers and publishers. It receives the request from the users and forwards the request to a node in the origin group (for broadcasters/publisher) or edge group (viewers/subscriber). It balances the incoming load into the nodes running in the backend.

**Origin Group:** Nodes in origin group distribute the streams to the nodes in the edge group. Viewers should not get connected to the nodes in the origin group to play the streams only to broadcast streams. 

**Edge Group:** Nodes (Media Server) in the edge group get streams from nodes in the origin group to send them to the viewers. Nodes in this group should not ingest stream and these nodes does not perform any actions like transcoding or transmuxing. 

**MongoDB:** ...


![Diagram that shows what nodes are involved in scaling WebRTC for video streams](https://github.com/xrchisense/xrevent-broadcaster-unity/blob/main/Documentation/Images/WebRTCScalingArchitecture.png)