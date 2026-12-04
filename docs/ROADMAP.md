# Essential Calculator roadmap

This roadmap separates evidence preservation from app reconstruction. Checkboxes indicate completed repository tasks only, not completed recovery of original source.

## Phase 1 — Preserve the baseline
- [x] Create repository documentation baseline.
- [x] Preserve original XAPK inspection report.
- [x] Preserve current recovery status and snapshot-header measurements.
- [x] Preserve recovered string inventory and Dart library URI list.
- [x] Record asset inventory and known module map.
- [ ] Add the extracted asset archive after it is available in the working environment and reviewed.
- [ ] Add a reproducible checksum manifest for the untouched XAPK and extracted archive.

## Phase 2 — Validate metadata extraction
- [ ] Obtain/build a compatible r2flutter + radare2 environment.
- [ ] Run snapshot/header diagnostics on the exact PopCalc ARM32 binary.
- [ ] Run metadata-only cluster allocation/fill traversal.
- [ ] Verify object counts, reference bounds and cluster stream boundaries.
- [ ] Export class, library, field, function-name and string metadata only after structural validation.
- [ ] Keep ARM32 disassembly/control-flow work separate until architecture support is validated.

## Phase 3 — Reconstruct the Flutter application
- [ ] Establish Flutter project and Android build configuration from verified environment requirements.
- [ ] Recreate calculator engine (parser, AST, evaluator, formatter, error handling).
- [ ] Recreate calculator state, keypad, top bar and scientific tray.
- [ ] Recreate history and persistence.
- [ ] Recreate unit and currency converter.
- [ ] Recreate themes, skins, settings, audio and haptics.
- [ ] Recreate visual effects and animations from verified assets and direct references.
- [ ] Apply Essential branding and ensure app-owned functionality is not premium-gated.

## Phase 4 — Verify and ship
- [ ] Compare screen-by-screen against PopCalc 1.7.5.
- [ ] Test arithmetic edge cases, scientific functions, history and conversion.
- [ ] Test settings persistence, themes, sound and haptics.
- [ ] Build and install a debug APK.
- [ ] Add Android release workflow only after the project builds locally/CI.
- [ ] Produce a signed release APK when signing configuration is available.

## Rules for trustworthy progress
- Never label inferred code as recovered source.
- Never mark a parser stage complete without structural validation.
- Keep the original XAPK untouched and separate from the app source tree.
- Preserve evidence and tool versions for each new recovery milestone.
