# Radio-T Listening App — Requirements

## Phase 1: Standalone Client App

The first version should be fully functional without any custom backend. The app connects directly to the Radio-T live stream.

### Requirements

- Play the Radio-T live stream directly from the public stream URL.
- Automatically reconnect after network loss or stream interruption.
- Support quick seek controls:
  - Rewind 5, 10, or 30 seconds.
  - Fast-forward 5, 10, or 30 seconds, where buffered content is available.
- Keep a local playback buffer while the app is running.
- Allow playback speed control when the listener is behind the live stream.
- Allow the listener to catch up to the live stream by playing buffered audio at increased speed.

## Phase 2: Backend-Assisted Streaming

The second phase adds a server-side component to make the experience more reliable and independent of the client’s local connection.

### Requirements

- Record or proxy the live stream on the server side.
- Prevent content loss when the listener’s internet connection drops.
- After reconnection, let the listener resume from the point where they lost connection.
- Allow the listener to catch up to the live stream at an increased playback speed.
- Support pause and resume for the live stream.
- Support rewind and seeking within the live broadcast.
- Support pre-show and post-show audio content.
- Send push notifications when the live stream starts.
