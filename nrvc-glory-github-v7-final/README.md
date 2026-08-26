# NRVC Glory Twibbon — GitHub/Vercel Ready

The approved NRVC / Glory artwork from the supplied reference image is embedded as a permanent asset.

## Root
- index.html
- styles.css
- app.js
- assets/glory-nrvc-transparent.png

## User flow
1. Upload runner photo
2. Enter event title
3. Optional activity screenshot
4. Adjust photo
5. Generate
6. Download 1080x1920 PNG

## Vercel
Use Framework Preset: Other
Root Directory: `./`
No build command
No output directory


## Transparent brand lockup
`assets/glory-nrvc-transparent.png` is the permanent vertical brand artwork. It has a transparent background and is sized for the vertical 1080×1920 canvas.


## V3 bug fix
Generate now validates the photo, redraws before export, and uses `canvas.toBlob()` for PNG creation. The transparent brand asset is loaded before initial render.


## V5 bug fix
Fixed a JavaScript syntax error in the heart-rate parser that prevented the entire preview renderer from running. Added a visible preview status and runtime error handler.


## V6 final fixes
- Tesseract.js is now explicitly loaded before `app.js`.
- OCR uses a Tesseract worker with a fixed page segmentation mode when available.
- Three preprocessed image variants are OCR-scanned.
- Brand artwork is rendered inside a dedicated vertical plate and has a text fallback if the asset cannot load.
- The canvas still exports 1080×1920 PNG.


## V7 final visual fixes
- The approved Glory/NRVC brand is embedded directly in `app.js`, so it cannot disappear because of a missing asset path.
- Result metrics use a condensed athletic font stack.
- Distance/time/pace/HR values no longer duplicate units.
- Footer reads `NIGHT RUN VERCITY`.
- OCR now includes a lower-half crop pass and stronger time/HR parsing.
