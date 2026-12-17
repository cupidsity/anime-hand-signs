# anime hand signs

Do an anime hand sign in front of your webcam and the effect happens on screen.
A small model trained on your own hands recognizes the sign, and three.js draws
the effect. Everything runs in the browser.

Signs: Kon, Bang, Domain Expansion, Divine Dogs, the alchemy clap.

## 1. record training data

```
cd capture
python3 -m http.server 8000
```

Open http://localhost:8000 and allow the camera. For each sign, record takes
until it gets a green tick (300 frames, or 600 for "Nothing"). Then press
Download and put `hand-signs-data.json` in `data/`.

For good results:

- move the sign around while you hold it: closer, further, tilted, both sides
  of the frame
- record in a couple of different lights and outfits
- "Nothing" teaches the model what isn't a sign, so include near-misses
  (almost-Kon, a plain finger point, a fist near your face)

The recorder saves hand-tracking points, not video or photos.
