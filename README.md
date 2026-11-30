# Teeth Whitening Try-On

Real-time teeth whitening preview in the browser, on the live camera or an uploaded photo.
It tracks the mouth with MediaPipe Face Landmarker, picks the teeth pixel by pixel inside the mouth opening,
and shifts their tone towards a whiter shade while keeping the frame's own shading, blur and grain.

Everything runs locally. The MediaPipe runtime and the face model are bundled, so it works offline. No images leave the device.

## Run

The app is a static folder. Serve it with any web server and open it in a browser:

```
python3 -m http.server 8766
```

Then open `http://localhost:8766` and click **Start camera** or **Upload photo** (you can also drop a photo onto the preview).

Don't open `index.html` by double-clicking it. Browsers won't load the bundled model or the camera from a `file://` page.
No Python? Run `npx serve -l 8766` in this folder and open `http://localhost:8766`.

To try it on a phone, deploy the folder to any static HTTPS host. The camera doesn't work over plain `http://` on another device.

## Controls

- **Shade**: Subtle, Natural, Bright, Brightest. These are presets of the Whitening slider.
- **Whitening**: how much of the yellow cast is removed.
- **Brightness**: how much the teeth are lifted. It is capped by the brightest skin in the frame, so teeth never glow in a dim frame.
- **Before / after split**: drag the handle across the picture.
- **Show detected teeth**: paints the pixels that are being changed in green, with the tracked mouth opening outlined.
- **Save snapshot**: downloads the current frame as a PNG.

## How it works

1. Face Landmarker gives 478 landmarks. The inner-lip ring is the mouth opening. If its area is tiny compared with the mouth width, the mouth is closed and the frame is drawn untouched.
2. Inside the opening, each pixel is classified by brightness and colour against the lips of the same face: teeth are brighter and less red than lips, gums and tongue, and brighter than the dark inside of the mouth. Only pixels connected to the middle of the opening are kept, so a wet highlight on the lip is not whitened.
3. The whitening is a tone change on the original pixels, not a painted overlay. The yellow or red cast is reduced towards a target taken from the whitest teeth pixels and the whites of the eyes in the same frame, so the result follows the frame's white balance. Shading between teeth, focus blur, compression and sensor grain are all kept because the original pixel detail is never replaced.
4. On the live camera only the colour thresholds are smoothed over time. The mask is rebuilt from every frame, so it does not lag behind the lips.

## Folder layout

```
index.html                         app (UI, tracking, whitening)
vision_bundle.mjs                  @mediapipe/tasks-vision (Apache-2.0)
vision_wasm_internal.js / .wasm    MediaPipe WASM runtime (SIMD)
vision_wasm_nosimd_internal.js / .wasm   MediaPipe WASM runtime (no SIMD)
face_landmarker.task               MediaPipe Face Landmarker model
```

If a bundled file is missing, the app falls back to public CDNs for the runtime and model.

## Known limits

- Heavily stained or brown teeth are close to gum and lip colour, so they are only partly detected and the effect is weak and patchy.
- A white object held in the mouth (a straw, a cigarette) is treated as teeth.
- Very small or low-resolution mouths (a face far from the camera) get a soft, approximate mask.
- Dark gaps and metal fillings are left as they are; missing teeth are not filled in.
- One face at a time.
