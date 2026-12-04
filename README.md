# Essential Calculator

**One calculator. One shared experience. Android + web.**

Essential Calculator is an independent reconstruction inspired by the supplied PopCalc 1.7.5 reference, with AXo / Essential branding. The goal is to match the original app's functionality and feel while keeping the Android and browser versions in sync.

## Try the web prototype

After the GitHub Pages workflow completes:

**https://4ksh2574.github.io/EssentialCalc/**

The current web build is an installable PWA. On Android, open the link in Chrome and use **Add to Home screen** / **Install app** when available. The same UI and calculator logic power the browser and installed web app.

## Current prototype features

- Standard arithmetic, brackets, percent, powers and factorial.
- Scientific panel: trigonometry, inverse trigonometry, logarithms, square root, constants.
- Degree / radian mode.
- Local calculation history.
- Unit conversion: length, mass, temperature, area, volume, time and speed.
- Light, dark and system appearance.
- Adjustable result precision.
- Optional sound and haptic feedback toggles.
- Offline app-shell caching.

## Project direction

1. Use the recovered PopCalc module map and assets as the reference.
2. Rebuild the calculator engine and interface in editable source.
3. Keep web and Android behavior in one shared codebase.
4. Add the complete converter, theme/skin system, sound packs, haptics, animations and platform integrations.
5. Package the shared app for Android after web parity and interaction testing are stable.

## Repository map

- `index.html` — first shared interactive web/PWA implementation.
- `manifest.webmanifest`, `sw.js`, `icon.svg` — install and offline support.
- `docs/FEATURE_MAP.md` — recovered modules mapped to implementation status.
- `docs/RECOVERY_STATUS.md` — binary and parser research status.
- `docs/REVERSE_ENGINEERING_REPORT.md` — original XAPK inspection.
- `docs/ARCHITECTURE_MAP.md` — inferred original module map.
- `docs/ASSET_MANIFEST.md` — original asset inventory.
- `docs/STRING_INVENTORY.md` — recovered string candidates and Dart paths.

## Reference facts

- Original package: `com.ornobaadi.popcalc`, version 1.7.5.
- Flutter / Dart AOT; runtime marker 3.13.4.
- Supplied app-code ABI: Android ARM32 (`armeabi-v7a`).
- Snapshot hash: `0451907c2eaa8467e848c0067bfe8ed4`.
- Decoded snapshot header: 111,484 objects, 679 clusters, 18,045 instruction-table entries.
- Original editable Dart source has not been recovered.

## Accuracy note

The current web build is the first functional prototype, not a feature-complete or pixel-perfect reproduction. Exact screen geometry, original theme catalog, sound behavior, complete parser semantics and native Android integrations still need reconstruction and testing. The original XAPK is kept as a separate reference input; its binary and third-party resources are not redistributed in this source repository.
