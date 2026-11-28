# Moon · live demo

Moon is a small companion for your desk, with a face made of light. It listens, talks back, follows you with its eyes, starts a chat now and then, and remembers the people who ask it to.

**Try it: https://thanh-van-2001.github.io/moon/**

## How the demo is put together

- **This repository** is the web page. Moon's face, its 100 expressions and the face tracking (MediaPipe Face Landmarker) run inside your browser.
- **The Moon server** handles hearing (Whisper), thinking (Claude, by Anthropic), the voice and Face ID. `backend.json` holds the server's current address, and the server updates that file itself whenever the address changes.

## Privacy

- The camera and microphone stay off until you turn them on.
- When you talk to Moon, or Moon speaks first, two things go to the Moon server and to Claude to write the reply: your words and, if the camera is on, one small still image.
- The server keeps no photos and no recordings.
- Face ID remembers a face only when you ask, and only for that visit.
- Text logs of conversations and feedback are kept for up to 30 days.

## Third-party files

- MediaPipe Face Landmarker, in `vendor/`, is licensed under Apache 2.0.
- The Be Vietnam Pro and IBM Plex Mono fonts, in `vendor/fonts/`, are licensed under the SIL Open Font License 1.1.

The licence texts are in `licenses/`.
