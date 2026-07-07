# CUK Accessibility App

This project is a Vite + React + TypeScript web app built for camera-based accessibility interactions. It uses browser-side MediaPipe vision models to support head tracking and eye tracking, then turns those signals into navigation and control actions inside the app.

## What the project does

- Runs fully in the browser with webcam input.
- Uses MediaPipe FaceLandmarker for head movement tracking.
- Uses MediaPipe FaceMesh for eye-tracking features.
- Supports calibration, smoothing, and sensitivity controls.
- Provides multiple accessible pages for voting, reading, welfare, and media interaction.

## Project steps completed

1. Set up the app with Vite, React, TypeScript, Tailwind CSS, and shadcn/ui components.
2. Built the main landing page and routed sections for the app.
3. Added webcam-based head cursor tracking with calibration logic.
4. Added eye-tracking support using MediaPipe FaceMesh.
5. Created feature pages for voting, reading, welfare hub, and media player flows.
6. Added UI controls for camera start/stop, calibration, smoothing, and sensitivity tuning.
7. Styled the app with a custom dark visual theme and motion effects.

## Main pages

- `/` - landing page and overview
- `/vote` - gaze-controlled voting flow
- `/reading` - reading and navigation support
- `/welfare` - welfare hub page
- `/media` - media player page
- `/demo` - demo route that points to the voting experience

## How it works

1. The user starts the camera.
2. MediaPipe detects face landmarks from the webcam stream.
3. The app computes head position or eye gaze movement.
4. The user calibrates while looking straight ahead.
5. Cursor movement is smoothed and mapped to on-screen controls.
6. The user can interact with app features without using a mouse or keyboard.

## Tech stack

- React
- TypeScript
- Vite
- Tailwind CSS
- shadcn/ui
- MediaPipe FaceMesh
- MediaPipe FaceLandmarker

## Development

Install dependencies:

```bash
npm ci
```

Run the app in development mode:

```bash
npm run dev
```

Build for production:

```bash
npm run build
```

Run tests:

```bash
npm run test
```

## Notes

- There is no local LSTM training file in this repository.
- The tracking logic uses browser-side MediaPipe models instead of a custom trained model file.
- Calibration stores a neutral head position and uses it as a reference for cursor movement.