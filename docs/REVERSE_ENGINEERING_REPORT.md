# PopCalc 1.7.5 — XAPK inspection report

## Input
- Package: `com.ornobaadi.popcalc`
- Version: `1.7.5` (version code `24`)
- XAPK contains base APK plus `armeabi-v7a`, English, and `mdpi` splits.
- Minimum SDK: 32; target SDK: 36.

## Confirmed framework and architecture
- Flutter application.
- The only native app-code ABI supplied is `armeabi-v7a`. Its `libapp.so` is ELF32 little-endian ARM (32-bit), not ARM64.
- `libapp.so` is compiled Dart AOT machine code. The APK does not contain editable Dart source files.
- The current public Flutter AOT decompilers reviewed for this pass document ARM64 and/or x86_64 support, not this 32-bit ARM target. Full Dart source reconstruction has **not** been achieved in this pass.

## Recovered structural metadata
Dart library/source-path strings embedded in `libapp.so` reveal the app's internal module structure.

### Calculator and engine
- `features/calculator/application/calculator_controller.dart`
- `features/calculator/application/calculator_state.dart`
- `features/calculator/presentation/calculator_screen.dart`
- `features/calculator/presentation/widgets/keypad.dart`
- `features/calculator/presentation/widgets/key_button.dart`
- `features/calculator/presentation/widgets/top_bar.dart`
- `features/calculator/presentation/widgets/scientific_tray.dart`
- `core/engine/` includes AST, expression, parser, evaluator, formatter, token and error modules.

### History, converter, units
- `features/history/presentation/history_sheet.dart`
- `core/storage/history_store.dart`
- `features/converter/application/converter_controller.dart`
- `features/converter/presentation/converter_screen.dart`
- `core/units/units.dart`
- `core/units/currency.dart`
- `core/storage/rates_store.dart`

### Themes, settings, storage and effects
- `features/themes/presentation/` includes theme store, theme detail, bundle sheet, preview overlay, theme cards and store widgets.
- `features/settings/presentation/settings_sheet.dart` and widget gallery.
- `core/storage/` includes settings, session, entitlement and purchase services.
- Calculator visual/effect modules include numeral animation, extruded number, grain overlay, ink spill, drop backdrop, celebration burst, sand worm and other custom widgets.
- Audio and haptics modules are present.

## Recovered assets
- 5 font files.
- 8 app-icon variants.
- 320 sound files across multiple sound packs.
- Custom shader files include `stretch_effect.frag` and `ink_sparkle.frag`.
- Texture and signature image assets are included in the asset archive.

## Important strings / behavior clues
- Scientific & Converter mode and unit/currency conversion are present.
- History storage uses `calc_history.jsonl`.
- Settings keys include sound pack/volume, haptics, scientific expansion, angle unit, theme mode, app icon and launch animation.
- Purchase-related strings indicate a one-time purchase model rather than a subscription.

## What this means for Essential Calculator
1. We have a reliable map of many original modules and a large portion of the visual/audio asset library.
2. The exact Dart source, comments, local variable names and project configuration are not in the XAPK.
3. A normal decompiler workflow cannot be assumed to work because the supplied `libapp.so` is 32-bit ARM. A compatible ARM32 Dart-AOT recovery tool or an ARM64 build from the developer would materially improve recovery.
4. The practical fallback is to reconstruct the Flutter project module-by-module using the recovered module map, strings, assets, and direct app behavior as references.

## Files
- `PopCalc_1.7.5_recovered_assets.zip`: extracted Flutter assets and font/notice manifests.
- Original XAPK retained separately as the untouched reference input.