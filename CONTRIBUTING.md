# Contributing to ARA 2968 — Everyday Guide · Moving

Thanks for helping the Everyday Guide make new neighborhoods feel familiar. Small, static, local-first.

## Ground rules
- **Local-first:** no accounts, tracking or network calls for user data.
- **Trilingual parity (i18n):** every string in English, Português (PT-BR) and Español (ES).
- **No build step:** `index.html` works directly or via GitHub Pages.
- **Accessible:** labeled controls, visible focus, contrast, keyboard-friendly.

## Before you commit
1. Run:

   ```bash
   node tests/run.mjs
   ```

2. Switch EN → PT → ES; no untranslated labels.
3. Check essentials, routines and admin flows on a narrow viewport.
4. Update `CHANGELOG.md` and `docs/guide.md` (three languages) when behavior changes.

## Commits & PRs
Small imperative commits. PRs note languages touched and paste `node tests/run.mjs` output.
