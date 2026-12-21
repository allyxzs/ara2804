# Contributing to ARA 2804 · Heritage Guide

Thank you for helping improve this local-first, trilingual (EN/PT/ES) heritage guide for the Civilizations theme.

## Before you start
- Run the test suite: `node tests/run.mjs` — it must pass before and after your change.
- Open `index.html` locally and try the feature in all three languages.
- Keep everything **local-first**: no accounts, no tracking, no network calls required for core use; user notes and routes stay on the device.

## i18n parity
- Every user-facing string must exist in English, Portuguese (pt-BR) and Spanish with the same meaning.
- When you add a guide section, scenario or label, add its PT and ES counterparts in the same change.
- Prefer local heritage terminology and gloss it in each language instead of flattening it into generic words.

## Heritage interpretation standards
- Label evidence levels: documented fact, inference, or traditional account. Never present a reconstruction or legend as excavated fact.
- Distinguish original fabric, later additions, restorations and modern reconstructions.
- Include multiple voices — builders, rulers, workers, colonised peoples and today's residents — and respect community protocols for sacred or living heritage.
- Accessibility is part of correctness: step-free alternatives, audio/tactile options and sensory notes belong in every route.
- Responsible tourism: flag fragile surfaces, carrying capacity and photography rules; recommend local guides and businesses where appropriate.

## Changes we welcome
- New routes, stop interpretations and scenarios with sources.
- Accessibility audits of existing routes.
- Translation fixes that preserve meaning and local terminology.
- Bug fixes with a failing-then-passing test in `tests/run.mjs`.

## Commit style
Use short imperative messages, e.g. `Add accessible route for hilltop sanctuary` or `Fix PT glossary parity`. One topic per commit.
