# Contributing to Scheme Saathi

Thank you for helping people find benefits they are entitled to. A wrong answer here can cost someone a benefit or waste a trip to a government office, so accuracy matters more than speed.

## Ground rules

1. **Eligibility is decided by the rules engine only.** No AI model may decide eligibility. A model may explain a result the engine already produced.
2. **Every rule needs an official source.** Link a government page (for example a ministry site, PIB, myScheme or the scheme's own portal). Mark a scheme `needs_official_check` if you could only find secondary sources, and say so in the pull request.
3. **No personal data.** Do not ask for, log or store names, Aadhaar numbers or documents. Answers stay on the device.
4. **Both languages.** Every user-facing text needs English and Hindi. Say in the pull request if the Hindi has not been reviewed by a native speaker.
5. **Update `lastVerified`** to the date you checked the sources.

## Setup

```bash
nvm use            # Node 22.12 or newer
npm install
npm run check      # typecheck, build and tests
```

## Adding or changing a scheme

1. Edit `src/data/schemes.json` (copy an existing entry).
2. Add any new question to `src/data/questions.json`. A question may only depend on questions listed before it.
3. Add tests in `tests/engine.test.ts` for the edge values (for example ages just inside and just outside a limit).
4. Run `npm run check`. The data tests fail on missing translations, missing sources or rules that point to unknown questions.

## Commits and pull requests

- Use [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `docs:`, `test:`, `chore:`.
- Keep pull requests small and focused, one scheme or one change at a time.
- CI must pass before merge.

## Reporting a wrong rule

Open an issue with the scheme name, what the app says, what the official source says, and a link to that source.
