# Scheme Saathi

![License: MIT](https://img.shields.io/badge/license-MIT-green)
![Node](https://img.shields.io/badge/node-%E2%89%A522.12-339933)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6)
![Runtime dependencies](https://img.shields.io/badge/runtime%20dependencies-0-brightgreen)


A voice-friendly, offline-first web app that tells people which Indian government schemes they may qualify for, in **English and Hindi**.

Many people never claim benefits they are entitled to, because the rules are scattered across PDFs and portals, mostly in English. Scheme Saathi asks a few simple questions and explains the result in plain language, with the documents needed, how to apply, and a link to the official source for every scheme.

> **Design rule:** eligibility is decided by a deterministic rules engine reading reviewed data files. An AI model must never decide eligibility. If an LLM is added later, it may only *explain* a result the engine already produced.

## Features

- **Adaptive questions.** Only questions that can still change the outcome are asked, one at a time.
- **Early ruling out.** One failed rule is enough to rule a scheme out, even with other answers missing.
- **Bilingual.** English and Hindi, switchable at any time.
- **Voice support.** Read-aloud and voice answers where the browser supports them.
- **Works offline.** Installable as an app, and the rules run on the device.
- **Private by design.** Answers stay on the device and are never stored or logged.
- **Transparent.** Each result shows why it matched, official source links and the date the rules were last checked. Schemes whose rules need confirming show a visible warning.
- **Accessible.** Large touch targets, keyboard focus styles, screen-reader friendly, light and dark themes.

## Technologies

| Area | Technology | Why |
|---|---|---|
| Language | **TypeScript 7** (strict mode) | Type-safe rules, questions and API shapes |
| Runtime | **Node.js 22.12+** | Server and tooling |
| Server | **Node built-in `node:http`** | No framework needed for one endpoint plus static files; **zero runtime dependencies** |
| Frontend | **Vanilla JavaScript (ES modules), HTML5, CSS custom properties** | Small, fast on low-end phones, no framework to maintain |
| Offline / install | **Service Worker** (stale-while-revalidate) and **Web App Manifest** | Works with poor connectivity, installable as a PWA |
| Voice | **Web Speech API** (`SpeechSynthesis`, `SpeechRecognition`) | Read-aloud and spoken answers, optional where supported |
| Build | **esbuild** | Bundles the same engine file for the browser |
| Dev runner | **tsx** | Runs TypeScript directly |
| Testing | **Vitest** | Engine, data integrity, API and security tests |
| Data | **JSON** (bilingual) | Reviewable by non-programmers, with sources and verification dates |
| CI | **GitHub Actions** | Typecheck, build and tests on Node 22 and 24 |
| Security | CSP, `nosniff`, strict input sanitising, request size limit, path traversal protection | Safe handling of untrusted input |

## Architecture

```mermaid
flowchart LR
  User([Person on a phone]) --> PWA[PWA: HTML, CSS, JS]
  PWA --> Engine1[engine.js, runs on the device]
  Engine1 --> Data[(schemes.json and questions.json)]
  Bot([Future: WhatsApp bot]) --> API[POST /api/match]
  API --> Engine2[engine.ts, same rules]
  Engine2 --> Data
```

The browser and the server use the **same engine source file**, so results are identical everywhere and the app keeps working offline.

## Project structure

```
src/
  engine.ts            pure rules engine: evaluate rules, choose the next question
  types.ts             shared types
  data.ts              loads the JSON data on the server
  app.ts               HTTP server: static files and POST /api/match
  server.ts            starts the server
  data/
    questions.json     questions, with conditions for when to ask them
    schemes.json       rules, benefits, documents, sources, last-verified date (EN and HI)
public/                the PWA: index.html, app.js, styles.css, sw.js, manifest
tests/                 engine, data and API tests
.github/workflows/     CI
```

## Getting started

Requires **Node.js 22.12 or newer** (`nvm use` reads `.nvmrc`).

```bash
git clone <your-repo-url>
cd scheme-saathi
npm install
npm start            # builds the engine for the browser, then serves http://localhost:3000
```

| Command | What it does |
|---|---|
| `npm start` | Build, then run the server (`PORT` environment variable, default 3000) |
| `npm run dev` | Same, with auto-restart on changes |
| `npm test` | Run all tests |
| `npm run typecheck` | Type-check with `tsc` |
| `npm run check` | Typecheck, build and tests (what CI runs) |

## API

`POST /api/match` takes the answers so far and returns results plus the next question to ask.

```bash
curl -s -X POST http://localhost:3000/api/match \
  -H 'Content-Type: application/json' \
  -d '{"answers":{"age":30,"has_bank_account":true,"income_tax_payer":false}}'
```

```jsonc
{
  "answers": { "age": 30, "has_bank_account": true, "income_tax_payer": false },
  "results": [
    {
      "schemeId": "apy",
      "status": "eligible",          // eligible | need_more_info | not_eligible
      "met": [ { "en": "…", "hi": "…" } ],
      "unmet": [],
      "missing": []
    }
    // …more schemes, eligible first
  ],
  "next": { "id": "owns_farmland", "type": "boolean", "text": { "en": "…", "hi": "…" } }  // null when done
}
```

Answers are sanitised: unknown fields, wrong types and out-of-range numbers are dropped. Bodies over 10 KB get `413`, invalid JSON gets `400`.

## Schemes included

| Scheme | Rules checked against |
|---|---|
| PM-KISAN | Official (pmkisan.gov.in, PIB) |
| Atal Pension Yojana | Official (myScheme, PFRDA, PIB) |
| Ayushman Vay Vandana (PM-JAY, age 70+) | Official (PIB, NHA) |
| PM Jeevan Jyoti Bima Yojana | Partly secondary sources, **needs official check** |
| PM Suraksha Bima Yojana | Secondary sources only, **needs official check** |
| Sukanya Samriddhi Yojana | Partly secondary sources, **needs official check** |

Rules were last checked on 17 December 2026. Schemes marked `needs_official_check` show a warning in the app. **Before showing this to real people, confirm those three on the official government pages and change `verification` to `official`.** PM Suraksha Bima still needs its official source URL.

## Adding or updating a scheme

1. Add a new object to `src/data/schemes.json` (copy an existing one).
2. Add any new question to `src/data/questions.json`. A question may only depend on questions listed before it.
3. Write English and Hindi text, with at least one official source URL and a `lastVerified` date.
4. Add edge-case tests in `tests/engine.test.ts`.
5. Run `npm run check`. Data tests fail on a missing translation, a missing source, or a rule that points to an unknown question.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full rules.

## Testing

Tests cover the engine (age boundaries, missing answers, early ruling out), a simulation of 500 users that checks every question flow finishes with every scheme decided, data integrity (translations, sources, valid dates), and the HTTP layer (sanitising, size limits, security headers, path traversal).

## Privacy and security

- Answers are processed on the device. The server never logs or stores them.
- The app never asks for Aadhaar numbers or documents. Keep it that way.
- A strict Content Security Policy is set on every response.

## Known limits

- **The Hindi text is a draft.** Have a native speaker review it before any pilot.
- Only central-government schemes are included. State schemes need a `state` question and per-state data.
- Income-based and category-based rules (for example scholarships) need more question types.
- Voice input and read-aloud depend on browser support, and Hindi voice quality varies by device.
- The UI has been written and syntax-checked but should be tested on real phones and browsers.

## Roadmap

- [ ] State-level schemes
- [ ] PostgreSQL storage with rule version history
- [ ] Admin panel for volunteers to update scheme data
- [ ] WhatsApp bot using `/api/match`
- [ ] LLM-written plain-language explanations, with an evaluation set (explanations only, never decisions)
- [ ] More languages
- [ ] Pilot with an NGO or outreach cell and publish real usage results

## Disclaimer

Scheme Saathi gives guidance based on published scheme rules. It is not an official government service or decision. Always confirm at the official source, or at your nearest bank, post office or Common Service Centre, before applying.

## Licence

[MIT](LICENSE)
