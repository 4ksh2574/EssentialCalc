# Essential Calculator

**Goal:** faithfully recreate the experience and functionality of PopCalc 1.7.5 as an independently buildable Essential Calculator app, using the owner's stated permission, recovered evidence, and direct behavior references.

> **Current state: research baseline only.** This repository currently preserves recovery notes and extracted metadata. It does not yet contain a buildable Flutter application or recovered original Dart source.

## Project priorities
1. Preserve PopCalc's original calculator experience, interaction model, visual effects, sounds, haptics, scientific functions, history, converter and customization.
2. Reconstruct only from verified evidence; label inferred behavior clearly.
3. Use Essential branding in the finished app.
4. Make the app's feature set available without premium gates in Essential Calculator's own implementation. Do not patch or tamper with the original binary's purchase checks.
5. Keep the original XAPK unchanged and separate as the reference baseline.

## Repository map
- `docs/RECOVERY_STATUS.md` — current technical status and limitations.
- `docs/REVERSE_ENGINEERING_REPORT.md` — initial XAPK inspection.
- `docs/ARCHITECTURE_MAP.md` — inferred module map.
- `docs/ASSET_MANIFEST.md` — inventory of extracted assets.
- `docs/RECOVERY_LOG.md` — chronological verified milestones.
- `docs/STRING_INVENTORY.md` — surviving strings and 68 Dart library paths.

## Important facts
- Original package: `com.ornobaadi.popcalc`, version 1.7.5.
- Flutter / Dart AOT release; runtime marker 3.13.4.
- Only supplied app-code ABI: Android ARM32 (`armeabi-v7a`).
- Snapshot hash: `0451907c2eaa8467e848c0067bfe8ed4`; mapped by r2flutter to its Dart 3.13.0 layout profile.
- Snapshot uses uncompressed pointers.
- 111,484 objects, 679 clusters and 18,045 instruction-table entries in the decoded header.

## Build status
No Flutter source project, Gradle wrapper, CI workflow or APK exists yet. This is intentional: a fake scaffold would not preserve the original app. The next engineering milestone is a validated metadata-only parse of the full-width ARM32 snapshot, followed by module-by-module reconstruction.

## Reference inputs
The original XAPK and extracted asset archive are not included in this documentation-only baseline. Keep the original binary separately and add reviewed research assets later when available.
