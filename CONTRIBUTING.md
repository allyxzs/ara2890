# Contributing to ARA 2890 — Historian · Old Photography

Thank you for helping improve this local-first, trilingual (EN/PT/ES) history and heritage agent.

## Principles
- **Local-first:** `index.html` must work offline in a browser, with no account, server, tracking or required network calls. User notes and images stay on the device.
- **Evidence first:** historical claims about old photographs must separate observation from inference, give date ranges with confidence, and name sources or visible clues.
- **Respectful heritage:** describe people and communities respectfully; label identifications as hypotheses when uncertain.
- **i18n parity:** every user-facing string, guide section and scenario summary must exist in English, Portuguese (pt-BR) and Spanish with equivalent meaning. Update `README.md`, `README.pt-BR.md` and `README.es.md` together.

## Before you commit
1. Open `index.html` locally and check the Historian workflows in EN, PT and ES.
2. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

3. Confirm the tests pass and that required files still exist: `index.html`, the three READMEs, `docs/banner.svg`, `docs/guide.md`, `examples/scenarios.md`, `CHANGELOG.md` and `LICENSE`.
4. Keep commits small and specific, with a clear message such as `Add dating clue for cabinet cards`.

## Content guidelines
- Prefer specific photographic knowledge: processes (daguerreotype, ambrotype, tintype, albumen, gelatin silver), mounts, studio imprints, fashion, signage and provenance.
- Avoid false precision; a justified date range beats an invented exact year.
- Do not add copyrighted photograph collections; link or describe sources instead.
- Keep examples usable offline and free of personal data.

## Pull requests
Describe what changed, which languages were updated, and the output of `node tests/run.mjs`. Screenshots are welcome for interface changes, but never include private family photographs without permission.
