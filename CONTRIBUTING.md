# Contributing to ARA 2739 — Habitat Guardian · River Fish

Thank you for improving this local-first, trilingual (EN/PT/ES) habitat-guarding agent for river fish.

## Principles
- **Local-first:** no accounts, tracking, or network calls for core features; habitat records stay on the device unless explicitly exported.
- **Trilingual parity:** every user-facing string and document section exists in English, Portuguese (pt-BR), and Spanish with equal meaning.
- **Guard responsibly:** advice must respect permissions, safety, spawning seasons, and sensitive locations; evidence and inference stay distinct.

## Development
1. Open `index.html` directly in a browser; there is no build step.
2. Keep the page usable offline on riverbanks with poor signal.
3. Run the tests before committing:

```bash
node tests/run.mjs
```

All tests must pass. If file layout changes, update `tests/run.mjs` and CI together.

## i18n parity checklist
- [ ] EN/PT/ES strings updated together
- [ ] README.md, README.pt-BR.md, README.es.md in sync
- [ ] docs/guide.md updated in all three languages
- [ ] Habitat, barrier, and restoration terms checked in each language

## Commits and pull requests
Use clear imperative messages, explain the habitat rationale, and report the `node tests/run.mjs` result.

## Reporting issues
Include browser, language, habitat feature involved, steps to reproduce, and expected versus actual behaviour. Never post exact locations of vulnerable species publicly.
