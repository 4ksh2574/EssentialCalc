# PopCalc 1.7.5 — Recovery Status (2026-12-04, v5)

## New verified progress

The PopCalc `libapp.so` snapshot header has now been decoded using the Dart 3.13 layout definition from the current r2flutter source. This is a structural read of the original binary, not a guess based on strings.

| Snapshot field | Observed value |
|---|---:|
| Snapshot kind | `2` |
| Snapshot length (including magic) | `0x12f2f3` bytes |
| Base objects | `7` |
| Total objects | `111,484` |
| Clusters | `679` |
| InstructionsTable entries | `18,045` |
| InstructionsTable data offset | `64` |
| Cluster stream starts | `0xbc` from snapshot base |
| Aligned data-image start | `0x12f500` from `libapp.so` file start in this ELF mapping |

The snapshot is a single combined Dart 3.13-era AOT snapshot. The embedded hash is `0451907c2eaa8467e848c0067bfe8ed4`, which the current r2flutter hash registry maps to the Dart 3.13.0 layout profile. The engine strings previously identified Dart SDK 3.13.4. The hash identifies the snapshot layout family; it should not be treated as proof of the exact patch release.

## Important parser finding — correction after source-code inspection

The current r2flutter source has Dart 3.13 and 3.14 combined-snapshot layout profiles. Its support page says the modern ObjectHeader name scanner is enabled only for compressed-pointer snapshots (CWS 4). However, inspecting the implementation itself revealed that the documentation is stale or incomplete:

- `modern_supported()` accepts both CWS 4 and CWS 8 for ObjectHeader snapshots.
- `modern_walk_is_rodata()` explicitly handles CWS 8 by treating the string and read-only metadata classes as objects stored in the data image.
- The modern walker contains separate allocation/fill handling for read-only objects when pointer compression is off.

That is a much better lead: the current implementation appears to contain the full-width cluster path PopCalc needs, even though the support page does not describe it correctly. This is source-code evidence, not yet a successful run against PopCalc.

The remaining compatibility concern is architecture. r2flutter documents AArch64 as its main instruction-analysis target. The snapshot cluster/object traversal is not itself based on ARM64 registers, but the tool's code-address mapping and broader radare2 analysis still need validation on PopCalc's ARM32 ELF. We should test the data/cluster extraction separately from any ARM64-specific disassembly or PP-register analysis.

## Confirmed application module map

A fresh extraction from the original `libapp.so` found 68 distinct `package:popcalc/...dart` paths. The list below is direct evidence of compiled modules retained in the snapshot; it does not mean their original source files have been recovered.

### Calculator and effects
- `features/calculator/application/calculator_controller.dart`
- `features/calculator/application/calculator_state.dart`
- `features/calculator/presentation/calculator_screen.dart`
- `features/calculator/presentation/widgets/backspace_icon.dart`
- `features/calculator/presentation/widgets/celebration_burst.dart`
- `features/calculator/presentation/widgets/coach_tip.dart`
- `features/calculator/presentation/widgets/doom_incursion.dart`
- `features/calculator/presentation/widgets/doom_mask.dart`
- `features/calculator/presentation/widgets/drop_backdrop.dart`
- `features/calculator/presentation/widgets/egg_hint.dart`
- `features/calculator/presentation/widgets/expression_line.dart`
- `features/calculator/presentation/widgets/extruded_number.dart`
- `features/calculator/presentation/widgets/grain_overlay.dart`
- `features/calculator/presentation/widgets/ink_spill.dart`
- `features/calculator/presentation/widgets/key_button.dart`
- `features/calculator/presentation/widgets/keypad.dart`
- `features/calculator/presentation/widgets/numeral_animator.dart`
- `features/calculator/presentation/widgets/sand_worm.dart`
- `features/calculator/presentation/widgets/scientific_tray.dart`
- `features/calculator/presentation/widgets/top_bar.dart`
- `features/calculator/presentation/widgets/whats_new_card.dart`

### Calculation engine
- `core/engine/ast.dart`
- `core/engine/calc_error.dart`
- `core/engine/evaluator.dart`
- `core/engine/expression.dart`
- `core/engine/formatter.dart`
- `core/engine/parser.dart`
- `core/engine/token.dart`

### History, conversion and settings
- `features/history/presentation/history_sheet.dart`
- `core/storage/history_store.dart`
- `features/converter/application/converter_controller.dart`
- `features/converter/presentation/converter_screen.dart`
- `core/units/currency.dart`
- `core/units/units.dart`
- `features/settings/presentation/settings_sheet.dart`
- `features/settings/presentation/hunt_note_sheet.dart`
- `features/settings/presentation/widget_gallery_sheet.dart`

### Themes, storage and platform integration
- `features/themes/presentation/dunesday_bundle.dart`
- `features/themes/presentation/purchase_feedback.dart`
- `features/themes/presentation/store_widgets.dart`
- `features/themes/presentation/theme_bundle_sheet.dart`
- `features/themes/presentation/theme_card.dart`
- `features/themes/presentation/theme_detail_sheet.dart`
- `features/themes/presentation/theme_preview_overlay.dart`
- `features/themes/presentation/theme_store_screen.dart`
- `core/theme/app_theme.dart`
- `core/theme/material_feel.dart`
- `core/theme/numeral_font.dart`
- `core/theme/skin_catalog.dart`
- `core/theme/theme_tokens.dart`
- `core/storage/entitlement_store.dart`
- `core/storage/play_purchase_service.dart`
- `core/storage/rates_store.dart`
- `core/storage/session_store.dart`
- `core/storage/settings_store.dart`
- `core/audio/app_sounds.dart`
- `core/haptics/app_haptics.dart`
- `core/quick_tile/quick_tile.dart`
- `core/review/review_prompter.dart`
- `core/tips/tips.dart`
- `core/update/update_prompter.dart`
- `core/whats_new/whats_new.dart`
- `core/widgets/home_widgets.dart`
- `core/window/app_window.dart`
- `core/app_icon/app_icons.dart`
- `features/splash/presentation/splash_screen.dart`
- `main.dart`
- `pad/pad_main.dart`

## What this means for Essential Calculator

We now have a more reliable feature inventory and an exact snapshot-level map. The original AOT machine code still does not turn back into the original editable Dart files automatically. The practical route is:

1. Port or run the current r2flutter modern walker against the full-width PopCalc snapshot, beginning with cluster allocation/fill validation and string/class/library extraction.
2. Keep code-address resolution separate until ARM32 instruction-table mapping is verified.
3. Validate every parser stage against object/reference counts and stream boundaries before trusting its output.
4. Use recovered module names, strings, assets and visual references to rebuild the original screens and behavior in editable code.
5. Reimplement any paid-gated functionality as available features in Essential Calculator's own implementation, rather than attempting to tamper with the original binary's purchase checks.
6. Preserve the original XAPK untouched as the reference baseline.

## Still not completed

- No editable original Dart source has been recovered.
- No validated full-width ARM32 class/function graph has been produced.
- No Essential Calculator APK has been built yet.
- Exact screen geometry, animations and interaction timing still need to be matched against the running PopCalc app or user-provided screenshots/recordings.

## Technical references

- r2flutter current support matrix: https://github.com/radareorg/r2flutter/blob/main/doc/support.md
- r2flutter modern ObjectHeader walker (implementation inspected for CWS 4 and CWS 8 handling): https://github.com/radareorg/r2flutter/blob/main/src/lib/dart_pool_modern.c
- r2flutter snapshot parser: https://github.com/radareorg/r2flutter/blob/main/src/lib/dart_pool_snapshot.c
- r2flutter Dart 3.13 layout profile: https://github.com/radareorg/r2flutter/blob/main/src/lib/dart_version.c
- Original PopCalc file remains at `/mnt/data/com.ornobaadi.popcalc_1.7.5.xapk`.

## Follow-up parser-source inspection (v5 addendum)

The r2flutter support documentation describes ARM64 as its main analysis target and does not claim validated ARM32 instruction analysis. Its implementation nevertheless provides useful full-width metadata paths:

- `modern_supported()` accepts both compressed-word-size 4 and 8 for ObjectHeader snapshots.
- The modern walker contains explicit CWS=8 handling for read-only objects in the data image.
- This suggests the allocation/fill metadata walker may be usable for PopCalc's uncompressed-pointer snapshot independently of ARM32 machine-code analysis.

This is a source-code inspection result, **not a successful parser run**. The remaining work is to execute the metadata path against the ARM32 ELF, confirm object/reference counts and fill boundaries, and isolate any architecture-dependent instruction processing. Do not treat class/function output as verified until those structural checks pass.

Repository setup note: this report and the recovered string inventory are preserved in this repository. The original XAPK and binary asset archive are intentionally not committed in this initial documentation-only baseline; they should be added as separately reviewed research inputs when available.


## Parser compatibility audit — upstream documentation/source conflict (2026-12-04)

A fresh check of the current upstream r2flutter main branch found an important qualification to the earlier CWS=8 lead:

- src/lib/dart_pool_modern.c: modern_supported() accepts ObjectHeader layouts when compressed_word_size is either 4 or 8.
- The same source explicitly routes CWS=8 string and read-only metadata classes through the data image; the relevant helper is modern_walk_is_rodata().
- However, upstream doc/support.md still states that the modern cluster naming scanner is enabled only for ObjectHeader + CWS=4. Its architecture section also identifies ARM64/AArch64 as the actual instruction-analysis target.

**Correct conclusion:** the source contains CWS=8 support logic, but the upstream support documentation does not claim that the complete modern cluster naming path is supported for CWS=8. Therefore we must treat PopCalc's CWS=8 path as **unverified**, not as established compatibility. The next test must determine whether the CWS=8 branch is reachable end-to-end and whether every allocation/fill stream validates. ARM32 instruction analysis remains a separate unsupported/unknown dimension.

### Reproducible test sequence once libapp.so is available

Build the upstream CLI in an environment with radare2 6.2.2+ and its development headers, then run one action per invocation:

1. bin/r2flutter -H libapp.so — verify detected hash, Dart layout, pointer width, and snapshot container.
2. bin/r2flutter -HH libapp.so — inspect VM/isolate cluster allocation and fill boundaries.
3. bin/r2flutter -HHH libapp.so — inspect the additional supported payload diagnostics.
4. bin/r2flutter -c libapp.so — attempt class metadata extraction only after the structural walk passes.
5. bin/r2flutter -z libapp.so — compare recovered ObjectPool-referenced strings with the existing string inventory.

Record stdout/stderr and compare the parser's reported base-object, object, cluster, reference, and stream-boundary values with the known PopCalc snapshot header. Stop on any count mismatch, unconsumed/truncated stream, invalid reference, or failed cluster fill. Do not run the full -AAA analysis as part of the first metadata-only test; instruction mapping is architecture-sensitive and must be evaluated separately.

Upstream references checked for this audit:
- https://github.com/radareorg/r2flutter/blob/main/doc/support.md
- https://github.com/radareorg/r2flutter/blob/main/src/lib/dart_pool_modern.c
- https://github.com/radareorg/r2flutter/blob/main/README.md

This audit does not claim a parser execution or source recovery. The original XAPK / libapp.so is not currently present in the working container or located in the Library, so binary-level validation remains blocked until that input is available again.


## XAPK reattached and prototype implementation started (2026-12-04)

The user reattached the original XAPK at `/mnt/data/com.ornobaadi.popcalc_1.7.5.xapk`. It was successfully opened and inspected. The package contains six ZIP entries: the base APK, ARM32 ABI split, English language split, MDPI density split, icon and manifest.

Verified package facts from the XAPK manifest:
- Package `com.ornobaadi.popcalc`, version 1.7.5 / version code 24.
- Minimum SDK 32, target SDK 36.
- Base APK 12,225,462 bytes; ARM32 split 19,100,644 bytes.
- ARM32 split contains `lib/armeabi-v7a/libapp.so` (7,635,528 bytes) and `libflutter.so` (8,615,900 bytes).
- Flutter asset bundle contains 5 app font families (Bebas Neue, PopFace Black, PopFace Narrow, Antonio Variable, Inter Variable), app icon artwork, noise texture, 2 shader sources and 320 sound files across 12 named sound packs plus 3 root-level sounds.

The original XAPK is now available in the current working session and its Flutter assets / native libraries were extracted into a temporary research workspace for inspection. The public repository does not contain the original APK, compiled libraries, publisher signature artwork or unreviewed audio/font redistribution assets.

### Shared implementation baseline

A first interactive web/PWA implementation has been committed at the repository root. It includes standard arithmetic, a scientific-key panel, DEG/RAD mode, history, common unit conversions, light/dark/system appearance, precision settings, sound/haptic toggles, an app manifest and an offline service worker. A GitHub Pages deployment workflow has also been added.

This is a working prototype baseline, not feature parity yet. The parser has not been exhaustively tested against PopCalc semantics, the original UI has not been pixel-matched, the full currency/unit catalog and theme/sound libraries are incomplete, and no native Android APK has been built. The chosen next direction is a single shared web-first implementation packaged for Android after behavior and layout are stabilized, so browser feedback maps directly to the installed app.
