# Essential Calculator — feature map

## Source evidence
The uploaded PopCalc 1.7.5 XAPK was inspected on 2026-12-04. Its base APK contains Flutter assets and its ARM32 split contains libapp.so / libflutter.so. The AOT binary exposes 68 application Dart path strings. This map records the modules that are visible in the binary and asset bundle; it does not claim the original Dart source was recovered.

## Confirmed application modules
- Calculator engine: AST, parser, token, expression, evaluator, formatter, calculation errors.
- Calculator UI: calculator screen, keypad, key button, expression line, top bar, scientific tray, numeral animator, backspace, coach tips and visual effects.
- Scientific functions and converter: scientific toggle, angle handling, unit converter, currency/rates storage.
- History: history sheet and JSONL history persistence.
- Settings: settings sheet, widget gallery, haptics, sound selection, display/theme controls.
- Themes / skins: theme catalog, previews, store and bundles.
- Platform features: quick settings tile, home-screen widgets, app icons, window integration, update/review prompts.

## First shared web implementation
- Standard arithmetic, parentheses, percent, powers, factorial, π and e.
- Scientific panel: sin/cos/tan and inverses, ln/log, square root and square.
- Degree/radian selection.
- Local calculation history.
- Unit conversion for length, mass, temperature, area, volume, time and speed.
- Light/dark/system appearance, precision, sound toggle and haptic toggle.
- Installable PWA shell with offline caching.

## Not yet implemented / requires further recovery
- Full original parser semantics and edge cases.
- Original theme/skin library and exact visual treatment.
- Full converter catalog and live currency-rate behavior.
- Original sound-pack selection and exact audio assets.
- Home-screen widgets and Android quick-settings tile.
- Original animations, easter eggs and screen geometry.
- Native Android package build and device QA.

The current web prototype is the first interactive parity surface, not a claim of feature-complete reproduction. The web and Android deliverables will share one UI/logic codebase so visual and behavior changes can be reviewed in the browser first.
