# ADR 0001: Use React Native, Android First

## Status

Accepted

## Context

The project is a mobile app for listening to the Radio-T live stream. The primary target is Android, but future iOS support is desirable.

The app will need reliable audio behavior, including live stream playback, reconnect handling, local buffering, seek controls, playback speed control, and eventually backend-assisted streaming and push notifications.

Cross-platform development is preferred if it does not significantly compromise the Android-first goal. React Native is attractive because it uses TypeScript and React, which are widely supported by developer tooling and LLM-assisted programming.

## Decision

We will build the app with React Native and TypeScript.

Development will focus on Android first. iOS support will be added later, but core app architecture should avoid unnecessary Android-only assumptions.

The playback implementation should use a mature native-backed React Native audio library rather than a custom JavaScript-only audio implementation.

Platform-specific behavior should be isolated behind small app-level abstractions where practical, especially for:

- Background audio playback
- Lock screen and media controls
- Audio session and audio focus handling
- Push notifications
- App lifecycle differences

## Consequences

Most UI and application logic can be shared between Android and iOS.

Android development can move faster without waiting for iOS setup, signing, testing, and platform-specific behavior.

iOS support will not be free. It will require later work for audio session configuration, background modes, APNs/push notification setup, packaging, and App Store requirements.

Keeping the audio and notification layers isolated should make future iOS support an incremental port rather than a rewrite.

## Follow-ups

- Choose the React Native project setup approach.
- Evaluate `react-native-track-player` for live stream playback and background controls.
- Define a small internal playback service API before building UI components around the audio library directly.
