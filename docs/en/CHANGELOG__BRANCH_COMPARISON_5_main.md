# Breaking changes: 5 -> main

Compared: `5` (57f7d12) -> `main` (895df85), generated 2026-12-07.

## Summary

The `main` branch targets Silverstripe framework 6 only (`^6.3.10`) and drops support for framework 4 and 5. Field validation signatures and the swatch helper's parent class changed. Some of these changes follow the framework 6 API, but the visible behaviour changes are listed below.

## Breaking changes

### PHP

- `SelectedColourPickerFormField::validate()` and `SelectedColourPickerFormFieldDropdown::validate()` no longer take a `$validator` parameter. They now return a `ValidationResult` instead of a `bool`. This follows the framework 6 API, so it is mostly an adaptation. Custom subclasses that override or call `validate($validator)` must be updated to `validate(): ValidationResult`. Errors are now added to the result, not reported through `$validator->validationError()`.
- `SelectedColourPickerFormFieldSwatches` now extends `SilverStripe\Model\ModelData` instead of `ViewableData`. This is a framework-driven change. Code that type-checks against `ViewableData` may be affected.
- `SelectedColourPickerFormFieldSwatches::get_swatches_html()` now escapes the field name, the colour names and the colour values (`Convert::raw2att` / `raw2xml`). Colour labels that contained intentional HTML will now be shown as escaped text.
- `SelectedColourPickerFormFieldSwatches`: swatch text colour is now black or white, chosen by `hex_black_or_white()`, instead of the inverted colour from `hex_invert()`. The swatch appearance changes. `hex_invert()` still exists.
- `hex_black_or_white()` throws an `Exception` for invalid hex colours. It is only used in new code.
- `DBColour::scaffoldFormField()` has a new signature: `(?string $title = null, array $params = []): ?FormField`. This follows the framework 6 API. Subclasses that override it must match the new signature.
- `DBColour::check_colour()` now uses `str_contains()` instead of `! strpos(...)`. A colour that begins with `#` at position 0 previously got a second `#` prepended. It no longer does. This is a behaviour change (unconfirmed for all inputs).

### Composer

- `silverstripe/framework` changed from `^4.0 || ^5.0` to `^6.3.10`. Framework 4 and 5 sites can no longer install this branch. Upgrade to framework 6 first.
- `fromholdio/silverstripe-colorpalette` changed from `3.x-dev` to `^4`. The package is now also fetched from a VCS repository, `git@github.com:sunnysideup/silverstripe-colorpalette.git`, so access to that repository is needed. Consuming projects may need to declare the same repository themselves, because `repositories` entries in a dependency are not inherited.
- `bimthebam/silverstripe-native-color-input` was raised from `^1.0` to `^1.1`.
- `tractorcow/silverstripe-colorpicker` was relaxed from `^4.1` to `*`. Any version is now accepted, which could pull in an incompatible release (unconfirmed).
