# de.marcbender.webrtc — Titanium WebRTC module

A native WebRTC module for [Titanium SDK](https://titaniumsdk.com/) apps that enables
peer-to-peer audio/video calls on **iOS** and **Android**.

The module handles the peer connection, camera/microphone capture and video rendering
natively. Signaling is left to your app: the module hands you the SDP offer/answer and
ICE candidates as events, and you deliver the remote peer's data back through module
methods. That means you can use any transport you like (WebSocket, socket.io, push,
or even manual copy/paste as the demo app does).

- iOS: based on the Google WebRTC framework (`ti.webrtc.podspec`)
- Android: based on the AppRTC demo, ships `libjingle_peerconnection_so` for
  `arm64-v8a`, `armeabi-v7a`, `x86` and `x86_64`

A demo video is included in [`webrtcdemo.mov`](./webrtcdemo.mov), and a full working
example app in [`testapp/`](./testapp) (see `testapp/Resources/app.js`).

## Installation

Add the module to your `tiapp.xml`:

```xml
<modules>
  <module platform="iphone">de.marcbender.webrtc</module>
  <module platform="android">de.marcbender.webrtc</module>
</modules>
```

### Android permissions

Declare the required permissions in your app's `tiapp.xml` (inside the
`<android><manifest>` section) and request the dangerous ones at runtime before
starting a call:

```xml
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
<uses-permission android:name="android.permission.BLUETOOTH" />
```

```js
Ti.Android.requestPermissions([
  'android.permission.CAMERA',
  'android.permission.RECORD_AUDIO',
  'android.permission.MODIFY_AUDIO_SETTINGS'
], function (e) {
  if (e.success) { /* open the call window */ }
});
```

### iOS permissions

Add `NSCameraUsageDescription` and `NSMicrophoneUsageDescription` to the `<plist>`
section of your `tiapp.xml` and request camera/microphone permissions via
`Ti.Media.requestCameraPermissions` / `Ti.Media.requestAudioRecorderPermissions`.

## Usage

```js
var webrtc = require('de.marcbender.webrtc');

// The call view renders the remote video fullscreen with the local video
// as picture-in-picture. Tap the PiP view to swap the feeds (Android).
var callView; // add this to a window
if (Ti.Platform.osname === 'android') {
  callView = webrtc.createView({ width: Ti.UI.FILL, height: Ti.UI.FILL });
} else {
  callView = webrtc.createWebRTC({ width: Ti.UI.FILL, height: Ti.UI.FILL });
}
```

### Starting and stopping a call

```js
webrtc.startWebRTC({
  userID: 'myUserId',        // your own id, echoed back as "socketId" in events
  fromUserID: 'remoteUser',  // optional: id of the peer you are talking to
  callInitiator: false       // true: create the offer automatically on connect
});

// ... later
webrtc.stopWebRTC({ userID: 'myUserId' });
```

On iOS the view is presented with `webrtc.open({ animated: true, userID: myUserID, asView: true })`
(see the demo app for the exact open/close sequence).

### Signaling flow

Caller:

1. `startWebRTC({...})`, then `createOffer({ userID })`
2. Receive the `offer` event → send `e.data` to the remote peer over your transport
3. When the remote answer arrives → `setRemoteAnswer({ userID, data })`

Callee:

1. `startWebRTC({...})`
2. When the remote offer arrives → `setRemoteOffer({ userID, data })`
   (the module creates the answer automatically)
3. Receive the `answer` event → send `e.data` back to the caller

Both sides:

- Receive `icecandidate` events → send `e.data` to the other peer
- When a remote candidate arrives → `setICECandidate({ userID, data })`

Once ICE completes, the `dialSuccess` event fires and media flows.

## API

### Methods

| Method | Arguments | Description |
| --- | --- | --- |
| `startWebRTC(opts)` | `userID`, `fromUserID` (optional), `callInitiator` (bool) | Initializes the peer connection and starts local capture. Fires `open`. |
| `stopWebRTC(opts)` | `userID` | Hangs up, releases camera/renderers. Fires `closed`. |
| `createOffer(opts)` | `userID` | Creates the SDP offer; result arrives via the `offer` event. |
| `setRemoteOffer(opts)` | `userID`, `data` (offer payload) | Applies the remote offer and creates an answer; result arrives via the `answer` event. |
| `setRemoteAnswer(opts)` | `userID`, `data` (answer payload) | Applies the remote answer. |
| `setICECandidate(opts)` | `userID`, `data` (candidate payload) | Adds a remote ICE candidate. |
| `switchCamera()` | – | Toggles front/back camera. |
| `switchMicrophone(opts)` | `state` (bool) | Enables/disables the local microphone. |
| `switchAudio(opts)` | `state` (bool) | Enables/disables the remote audio (speaker mute). |
| `switchVideo(opts)` | `state` (bool) | Enables/disables the local video track. |
| `createDataChannel(opts)` (iOS) | `userID` | Creates a data channel. On Android a data channel is created automatically. |

### Events

| Event | Payload | Description |
| --- | --- | --- |
| `open` | – | `startWebRTC` was called. |
| `offer` | `data` (JSON string `{sdp, type}`), `socketId`, `fromUserId` | Local offer is ready — relay it to the remote peer. |
| `answer` | `data` (JSON string `{sdp, type}`), `socketId`, `fromUserId` | Local answer is ready — relay it to the remote peer. |
| `icecandidate` | `data` (JSON string `{id, label, candidate}`), `socketId`, `fromUserId` | A local ICE candidate was gathered — relay it to the remote peer. |
| `dialSuccess` | – | The peer connection is established (DTLS connected). |
| `closed` | – | The call/channel was closed. |

The `data` payloads are portable between platforms: an offer created on iOS can be fed
to `setRemoteOffer` on Android and vice versa.

### ICE servers

Google's public STUN servers (`stun.l.google.com:19302`, `stun1.l.google.com:19302`,
`stun2.l.google.com:19302`) are configured by default. For connections across
restrictive NATs you will typically also need a TURN server (not yet configurable
from JavaScript — see `DirectRTCClient.initIceServer()` on Android and the iOS module
sources if you need to add one).

## Building the module

### Android

```bash
cd android
ti build -p android --build-only
```

The packaged module zip ends up in `android/dist/`.

### iOS

```bash
cd ios
ti build -p ios --build-only
```

The packaged module zip ends up in `ios/dist/`.

## License

See the platform folders for third-party licenses (the Android sources are derived
from the WebRTC project's AppRTC demo, BSD-style license).
