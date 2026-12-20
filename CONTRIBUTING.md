# Contributing to ARA 2644 — Landscape Guide · Earthquakes

Thank you for improving this local-first, trilingual (EN/PT/ES) earth and climate agent. Code, documentation, translations and guided-walk examples are welcome.

## Ground rules

- **Local-first:** `index.html` and GitHub Pages work with no account, server, tracking or required network; notes stay in the browser until exported.
- **Trilingual parity (i18n):** every visible string and checklist exists in English, Portuguese and Spanish, updated together.
- **Respectful guiding:** interpret landforms and damage accurately, ask permission for stories and close photos, and never recommend entering damaged buildings or unstable ground.
- **Small changes:** one topic per commit or pull request.

## Tests

```bash
node tests/run.mjs
```

Run before and after changes; CI runs the same command. Tests check files, trilingual markers and the Landscape Guide/Earthquakes identity.

## Workflow

Open `index.html` in all three languages, edit the smallest set of files, keep guide and scenarios consistent, run tests, and describe verification and translation choices.
