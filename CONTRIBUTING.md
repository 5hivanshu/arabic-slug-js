# Contributing to arabic-slug-js

Thanks for your interest! This is a small, zero-dependency library, and
contributions of all sizes are welcome — especially transliteration fixes
from native speakers of Arabic dialects, Persian, Urdu and Kurdish.

## Getting started

```bash
git clone https://github.com/mohmad-dev/arabic-slug-js.git
cd arabic-slug-js
npm install
npm test
```

`npm test` builds the ESM and CommonJS outputs and runs the
[`node:test`](https://nodejs.org/api/test.html) suites in `test/`.
`npm run typecheck` type-checks the source without emitting files.

## Guidelines

- **No runtime dependencies.** The published package must stay
  zero-dependency; TypeScript is a dev dependency only.
- **Add a test for every change.** Transliteration behaviour lives in
  `src/index.ts` and is covered in `test/arabic-slug.test.mjs`. If you
  change how a word is transliterated, show the Arabic input and the
  expected slug in a test.
- **Keep slugs stable.** Changing the output for existing inputs is a
  breaking change for anyone using these slugs in URLs, so explain the
  reasoning in the pull request.
- **Match the existing style**: strict TypeScript, no default-export-only
  APIs, JSDoc on public functions.

## Reporting issues

Open an issue with:

1. The exact input string (copy-paste it, diacritics included).
2. The slug you got.
3. The slug you expected, and why.

That is usually enough to reproduce and fix transliteration problems
quickly.

## Pull requests

1. Fork the repo and create a branch from `main`.
2. Make your change with tests.
3. Run `npm test` and make sure everything passes.
4. Open the pull request describing what changed and why.

By contributing, you agree that your contributions will be licensed under
the [MIT License](LICENSE).
