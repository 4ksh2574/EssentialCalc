# Recovered architecture map

This is a module map inferred from retained Dart library URI strings in the compiled PopCalc 1.7.5 AOT snapshot. It is not recovered source code and does not establish exact runtime dependencies between modules.

## Core calculation engine
- AST, token, expression, parser, evaluator, formatter, calculation errors.

## Calculator UI and state
- Calculator controller and state.
- Calculator screen, keypad, key button, top bar, scientific tray, expression line, backspace icon.
- Visual modules: numeral animator, extruded number, grain overlay, ink spill, drop backdrop, celebration burst, sand worm, coach tips, Easter-egg/hidden-scene modules.

## History and conversion
- History sheet and persistent history store.
- Converter controller/screen, unit definitions and currency conversion/rates.

## Themes and customization
- App theme, Material feel, numeral font, theme tokens, skin catalog.
- Theme store, detail sheet, bundle sheet, preview overlay, theme cards and store widgets.

## Platform and supporting services
- Settings, session, entitlement and purchase services.
- Audio, haptics, quick settings tile, home-screen widgets, app icon, window integration.
- Tips, update prompt, review prompt, What's New and splash screen.

## Entrypoints
- `main.dart` and `pad/pad_main.dart`.

See [STRING_INVENTORY.md](STRING_INVENTORY.md) for the complete 68-path list and extracted readable strings.
