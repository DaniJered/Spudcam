# SpudCam

Turn your face into a talking potato, live in the browser.

**Live:** https://spudcam.vercel.app

SpudCam tracks your face with the camera, cuts out your real eyes, eyebrows and mouth, and puts them on a 3D-lit potato that follows you around the frame, tilts with your head, and squashes and stretches with your expressions.

## Features

- Five potatoes: Classic, Devil, Angel, Vampire and Orange, each with its own background
- Follows your head position, distance and tilt
- Reacts to your face: open mouth, smile, raised eyebrows, head turns
- Snap photos (PNG) and record clips with your voice (MP4 or WebM)
- Use a photo instead of the camera
- Full screen mode (button, `F` key or double-click; `Esc` to exit)
- Tweaks: mirror, face size, how much potato colour goes on your features, wobble

Everything runs on your device. Nothing is uploaded.

## How it works

- **Face tracking:** [MediaPipe Face Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/face_landmarker) (478 points), loaded from a CDN
- **Drawing:** plain Canvas 2D. Eyes and lips are cut along their outlines with a soft blurred mask, straightened against head tilt, and blended into the potato skin
- **Potato body:** rendered pixel by pixel once per skin from a height field with noise bumps and dimples, then lit with diffuse and specular light
- **Recording:** `MediaRecorder` on the canvas stream plus the microphone

It is a single `index.html` with no build step.

## Run it locally

Camera access needs `localhost` or HTTPS, so serve the folder instead of opening the file:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

Any static host works. On Vercel, import this repository with no framework and no build command.
