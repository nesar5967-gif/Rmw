# Radio Path Profile – Android-ready Web App

## What is included
- Online OpenStreetMap map (Leaflet)
- Two station coordinate inputs and map point picking
- SELEX frequency preset: 1350–2700 MHz
- L3 Harris frequency preset: 4400–5000 MHz
- Independent antenna height selectors at each station: 18 m / 24 m
- Online terrain elevation lookup (OpenTopoData SRTM90m, ASTER30m fallback)
- Terrain / straight LOS / first Fresnel zone profile chart
- Print / Save as PDF via Android or desktop print dialog

## Run
Serve this folder over HTTPS or localhost. Opening `index.html` directly may block network requests in some browsers.
For a quick local server:
`python -m http.server 8000`
Then open `http://localhost:8000`.

## Android APK packaging (Capacitor)
1. Install Node.js and Android Studio.
2. In this folder run:
   `npm init -y`
   `npm install @capacitor/core @capacitor/cli @capacitor/android`
3. Add to package.json: `"scripts":{"build":"echo web app ready"}` and configure Capacitor webDir as `"."`.
4. Run `npx cap init "Radio Path Profile" "com.example.radiopathprofile"`
5. Run `npx cap add android` and `npx cap sync android`.
6. Open `android` with Android Studio and build APK.

## Important limitations
- This is a functional starter/prototype, not a validated RMW-equivalent engineering tool.
- OpenTopoData public endpoints have rate limits, coverage/resolution limitations and may be unavailable. Online tiles/API require internet.
- SRTM90m / ASTER30m elevation samples can miss narrow obstacles, buildings, trees, towers and some terrain details.
- The current profile uses straight-line interpolation between station coordinates and a simplified Fresnel/clearance screening calculation. It does not yet implement full geodesic sampling, terrain obstruction validation, configurable K-factor, detailed Earth-curvature correction, antenna pattern, diffraction, or a certified radio link budget.
- Treat antenna heights as heights above local ground. The 18 m / 24 m values and frequency ranges are user-provided presets, not independently verified manufacturer specifications.
- Validate against RMW and approved engineering procedures before operational use.
