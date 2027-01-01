# Rider Talk

Rider Talk is a voice room for all road riders: bike and scooter riders, riding clubs, delivery partners, and people travelling together by car. Friends can stay in one conversation while they ride.

It is privacy-focused. There is no account and no phone number. You choose a display name. Voice goes from phone to phone through the host phone. It does not go through a voice server, and the app does not record the conversation.

This repository holds the public Android download only. It does not contain the app source code.

**Early access. Android 8.0 or newer. arm64 phones.**

## Download

Latest release: [Rider Talk latest release](https://github.com/CrazyApps-vibe/rider-talk-releases/releases/latest)

Direct APK for this version: [RiderTalk-v0.17.2.apk](https://github.com/CrazyApps-vibe/rider-talk-releases/releases/download/v0.17.2/RiderTalk-v0.17.2.apk)

## Install

1. On the phone, allow installs from unknown sources for the browser you use. Android calls this permission **Install unknown apps**.
2. Download the APK in plain Chrome. Do not use a download manager.
3. Open the downloaded APK and install it.
4. Open Rider Talk, choose a display name, and allow the microphone.

A later update installs over this build only if it is signed with the same release key. After this version is installed, Rider Talk can check this releases page for a newer APK.

## Features

- Voice rooms for up to 10 riders, with large controls, a floating mute bubble, and a room that stays open when the screen turns off
- Private rooms joined by the 10-digit code, invite link, or QR, and public rooms listed with the host name and rider count
- Quick pings: Stop, Fuel, Police ahead, Slow down, Regroup, and up to 3 custom pings
- Ride mode with a large mute button, who is talking, and volume-key talk while that screen is open
- Trip rooms with a name, start time, reminder, and invite
- Regroup alerts with optional location sharing, distance and direction, and a small group map
- SOS hold and countdown, plus optional crash detection that is off by default
- End-to-end encryption for private rooms. The host phone relays the room and can hear it, as a member. Firebase never sees audio or keys
- Offline nearby rooms over a local hotspot, joined by QR, with no internet
- English, Tamil, Hindi, and Kannada
- In-app update check from this public releases page
- Liquid Glass chrome on bars, cards, buttons, and sheets. Settings, Appearance, Glass effects can be Full, Reduced, or Off

The relay for networks that cannot connect directly is coming soon and is off in this version.

## Privacy

- Sign-in is anonymous. The app does not ask for an email address, password, or phone number.
- Voice is cleaned on the phone and sent to the host phone. Firebase does not carry the voice audio.
- The app does not record the room.
- Firebase stores only what an online room needs to be found and run: the room code, display names, who is present, connection-setup messages, and the block list. Those connection-setup messages are deleted when the phones connect, and again when a rider leaves.
- Closing a room, or the last rider leaving, wipes the room record, member list, presence, connection-setup messages, block list, room code, and public listing.
- Location sharing is off until a rider turns it on. Coordinates travel phone to phone. They are never written to Firebase.
- Pings also travel phone to phone and are not stored in Firebase.
- End-to-end encrypted. The host's phone relays and can hear the room, as a member. Firebase never sees audio or keys. A rider can join a private room with the 10-digit code. The host phone sends the room key to that rider phone to phone.
- Crash detection is off by default. Rider Talk is not an emergency service.
- Checking for updates asks GitHub for the latest public release. That request does not include the display name, room code, or voice.

## Changelog

- 0.17.2: Fixes microphone foreground-service crash and makes Microphone mandatory before opening rooms. Makes the crash report card scrollable and dismissible. Fixes private room audio routing (AudioSwitch), reliable ordered control/key handshake, SDP deduplication, and encryption key-index sync. Makes the floating mute bubble reliably draggable with safe screen bounds. Adds Ride Mode custom pings and Liquid Glass polish across screens, sheets, and QR/trip flows.
- 0.17.1: Light mode uses a light backdrop, dark text, and glass chrome that follows the theme. Status and navigation bars follow the theme. Offline actions are buttons. The tab bar clears the gesture area.
- 0.17.0: Liquid Glass chrome on bars, cards, buttons, and sheets. Glass effects can be Full, Reduced, or Off. Ride mode and Battery Saver use a flat tint.
