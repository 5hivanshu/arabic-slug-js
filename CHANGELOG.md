# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0]

### Added

- Initial release.
- `arabicSlug` (alias `slugifyArabic`, default export) converting Arabic and
  mixed Arabic/Latin text into URL-safe slugs, with `separator`, `lowercase`,
  `maxLength` (word-boundary) and `preserveArabic` options.
- `replacements` option for `arabicSlug`: a custom string map applied before
  built-in transliteration, longest-key-first in one pass.
- `makeUniqueSlug(base, existing, options?)` returning `base` when free, or
  the first free `base-2`, `base-3`, ... variant (case-insensitive).
- `transliterateArabic` with digraphs (th/kh/dh/sh/gh), diacritic and tatweel
  stripping, Arabic-Indic and Extended digit conversion, and Persian/Urdu
  letter coverage.
- Dual ESM/CJS builds with matching TypeScript declarations for both, zero
  runtime dependencies, Node >= 18.
