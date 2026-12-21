# Contributing to ARA 3045 — Dreamer · Imaginary Islands

Thanks for helping the Dreamer dream better. This is a small, local-first, trilingual (EN/PT/ES) project: one `index.html`, no build step, no server, no tracking.

## Ground rules
- **Local-first, always.** No network calls, analytics, accounts, or remote models. If a feature needs a server, it belongs in a different project.
- **i18n parity.** Every user-facing string must exist in English, Portuguese (pt-BR), and Spanish (es) in the same pull request. A missing translation is a bug, not a follow-up.
- **Single file.** The agent ships as one `index.html` so it works offline and on GitHub Pages without a build.
- **Dream logic.** Prefer evocative, specific fragments over generic fantasy filler; one impossible rule per island.

## Before you open a pull request
1. Open `index.html` locally and try your change in all three languages.
2. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

   It must pass with no failures. CI runs the same command on every push and pull request.
3. If you touched strings, grep for the key in EN, PT, and ES to confirm parity.
4. Keep commits small and descriptive (for example, `Add Portuguese dream prompts`).

## Reporting issues
Include the language you used, the prompt or fragment you started from, what the island generated, and what felt wrong. Screenshots help; exported fragments help more.

## Code style
Plain HTML/CSS/JS, no dependencies. Match the existing formatting, keep functions small, and comment the *why* of dream-generation choices rather than the *what*.
