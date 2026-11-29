# Changelog

## [Unreleased] — from 9ea7dfd to 57f7d12 (2026-11-29)

### Changed
- The font colour paired with a background colour is now emitted under a CSS variable named after the field (e.g. `--colour-<field-name>-font`) instead of a generic `-font` name, so several colour fields on one page no longer overwrite each other's font colour.
- Font colour handling was simplified: a background-colour field always returns its readable contrast colour as the font colour and its own value as the background colour. Font-colour fields now follow the same logic rather than swapping the two.
- Colour validation now falls back to the default (white for backgrounds, black for fonts) when the colour is empty, before any other processing. Previously the fallback was effectively unreachable.
- Swatch IDs now use a cryptographically secure random number generator.
- Internal tidy-up for Silverstripe 5 compatibility: stricter string typing, use of `::create()` factories, modern PHP string helpers, and removal of redundant code and docblocks. No intended behaviour change beyond the items above.

### Fixed
- Fixed font colour selection for background colours (contrast calculation) and enforced string types, avoiding errors when a colour value is null or non-string.

### Dependencies
- `fromholdio/silverstripe-colorpalette`: `dev-master` -> `3.x-dev`. The custom VCS repository pointing at the sunnysideup fork has been removed from `composer.json`, so the package now resolves from Packagist.

### ⚠️ Review carefully
- Dependency source change: the colorpalette package no longer comes from the sunnysideup fork and now tracks a development branch (`3.x-dev`). Confirm the upstream version contains any fork-specific fixes and that installs still resolve.
- Behaviour change in CSS variable naming (`-font` variable now prefixed by the field name): any custom CSS or templates relying on the old name will need updating.
- Behaviour change in font/background colour getters for font-colour fields: check templates that use them.


To save time and speed up development, we do not maintain a change log.

Please see commit log on github for changes or contact Sunny Side Up for more information.
