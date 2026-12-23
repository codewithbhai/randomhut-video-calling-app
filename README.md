# RandomHut

RandomHut is an Android app that matches two online users for a one-to-one video call.

**Google Play:** [RandomHut](https://play.google.com/store/apps/details?id=com.freevideocalling.RandomHut)

## Features

- Sign in with Google
- Match with a waiting user, or wait for the next user
- One-to-one video call
- Turn the microphone and camera on or off
- Coin balance, with rewarded ads to earn coins
- In-app updates

## Tech stack

- **Language:** Java
- **UI:** XML layouts, View Binding, Lottie
- **Video call:** WebRTC with PeerJS, running in a WebView
- **Firebase:** Authentication, Realtime Database, Crashlytics, Analytics
- **Ads:** AdMob rewarded ads
- **Images:** Glide

## Architecture

- Firebase Realtime Database keeps the list of waiting users. The app joins a waiting user or creates a new room.
- The call runs in a local web page inside a WebView.
- A JavaScript bridge connects the Android screen and the web page, for example to mute the microphone.

## Screenshots

Screenshots are on the [Google Play page](https://play.google.com/store/apps/details?id=com.freevideocalling.RandomHut).

## Source code

The source code is private. I can explain the design and my work on this app in an interview.
