# Foggy Window 🪟

A browser demo that turns your webcam into a fogged-up window. Wipe the fog away with your hand in the air — no touch, no mouse.

## What it does

- Tracks your hand(s) in real time with **MediaPipe Hands** (loaded from CDN).
- Draws a procedural "frosted glass" layer over the video — condensation grain, cloudy patches, streaks, and raindrops.
- Clearing is done with canvas `destination-out` compositing, so wiped areas reveal the live camera underneath.

## Interactions

| Gesture | Effect |
|---|---|
| **One finger** (point) | Clears a fine spot where your fingertip is. |
| **Open palm** | Detects the whole hand and clears at each MediaPipe landmark point (21 dots, no bone strokes). |
| **Press `R`** | Re-fogs the whole window. |

## Requirements

- A modern browser (Chrome/Edge recommended; Firefox also works).
- A webcam, and camera permission granted.
- Internet access (MediaPipe scripts + model files load from `cdn.jsdelivr.net`).

## Run it

Camera access needs a **secure context** (`localhost` or `https`), so serve the folder instead of double-clicking the file.

```bash
# from this folder
python3 -m http.server 8000
```

Then open **http://localhost:8000** in your browser.

Alternatively, use the VS Code **Live Server** extension.

## Files

- [`index.html`](index.html) — the entire app (no build step, nothing to install).

## Notes

- The camera feed is mirrored so it behaves like looking in a mirror.
- Tracks up to 2 hands at once.
