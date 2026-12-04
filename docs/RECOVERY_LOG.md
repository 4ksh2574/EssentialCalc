# Recovery log

## Baseline
- Inspected PopCalc 1.7.5 XAPK; package `com.ornobaadi.popcalc`, version code 24.
- Identified Flutter and a single supplied app-code ABI: `armeabi-v7a`.
- Confirmed `libapp.so` is ELF32 ARM / EABI5.
- Identified Dart SDK runtime marker 3.13.4.
- Snapshot hash: `0451907c2eaa8467e848c0067bfe8ed4`; current r2flutter registry maps it to the Dart 3.13.0 layout epoch.
- Snapshot features include `no-compressed-pointers`.
- Recovered 68 app-owned Dart library URI paths and 1,327 readable multi-word string candidates.
- Asset extraction previously identified fonts, icon variants, sounds, shaders and textures.

## Snapshot header decode
- Snapshot kind: 2
- Snapshot length: 0x12f2f3 bytes
- Base objects: 7
- Total objects: 111,484
- Clusters: 679
- Instruction-table entries: 18,045
- Instruction-table data offset: 64
- Cluster stream begins at 0xbc from snapshot base
- Aligned data-image start: 0x12f500 from libapp.so file start in the inspected ELF mapping

## Parser findings
- Jadart's documented 3.13 ARM32/uncompressed combination is not validated; do not force an unsupported profile.
- r2flutter source has a Dart 3.13 combined-snapshot layout and explicit CWS=8 ObjectHeader handling, including read-only data-image objects.
- This is a promising metadata route, but has not yet been run and validated against PopCalc.
- r2flutter's architecture-dependent ARM64 analysis should be kept separate from architecture-neutral snapshot metadata parsing.

## Not yet done
- No editable original Dart source recovered.
- No validated class/function graph extracted.
- No validated ARM32 instruction analysis.
- No Essential Calculator Flutter project or APK built.


## 2026-12-04 — XAPK reattached and shared web prototype

- Reopened the reattached 31.47 MB XAPK successfully.
- Extracted and inspected base APK Flutter assets and ARM32 native split in a temporary workspace.
- Confirmed 5 app font families, 8 custom app icon assets, 2 shader sources, 320 sound files across 12 packs plus 3 root-level sounds.
- Added the first interactive Essential Calculator web/PWA implementation to `index.html`.
- Added PWA manifest, SVG app icon, offline service worker, feature map and static GitHub Pages workflow.
- Added settings, standard/scientific calculator keys, DEG/RAD, local history and common unit conversions.
- JavaScript syntax, service-worker syntax and manifest JSON checks passed. Checked all document IDs for duplicates and all JavaScript ID selectors for missing elements; none found.
- Ran 9 focused parser checks (arithmetic precedence, grouping, trig in degrees/radians, square root, logarithm, factorial, exponent associativity and percent); all passed.
- First GitHub Pages workflow reached Configure Pages but could not create the Pages site because the GitHub integration lacks repository Pages administration permission. One-time manual setup is required: repository Settings → Pages → Build and deployment → Source → GitHub Actions. Then the workflow can deploy normally.

This milestone is a functional web/PWA prototype, not native APK delivery or complete PopCalc parity. The next phase is visual comparison against screenshots from the original app, feature-by-feature engine validation, and Android packaging of the same shared codebase.
