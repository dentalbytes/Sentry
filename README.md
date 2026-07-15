# Sentry — CHW Triage Companion (Prototype)

A single-page, front-end-only prototype demonstrating **Sentry**, a proposed offline-first
red-flag triage tool for community health workers (CHWs) in low-resource, low-connectivity
settings.

**This is a concept demo, not a validated clinical tool.** Triage logic is illustrative
(adapted from WHO IMCI child danger signs, standard maternal danger-sign guidance, and the
WHO/ICRC/MSF Interagency Integrated Triage Tool) and would need clinical advisory sign-off
before any real deployment.

## What it demonstrates

- Icon + voice-first symptom intake (three modules: child, maternal/newborn, adult)
- Automatic red / yellow / green classification ("most severe finding wins" logic)
- Offline-first case capture with a simulated sync queue
- An SMS-emergency-fallback banner for red cases with no simulated connectivity
- English / Hindi language toggle, with text-to-speech via the browser's Web Speech API
- A lightweight "Supervisor" view aggregating cases captured in the session

## Running it

It's a single static HTML file with no build step and no dependencies — just open
`index.html` in a browser, or serve the folder with any static file server:

```bash
npx serve .
```

## Deploying

This repo is a plain static site, so it deploys to [Vercel](https://vercel.com) with zero
configuration — just import the repo as a new Vercel project (Framework Preset: **Other**)
and deploy.

## Notes

All data lives in memory in the browser tab for the session only (no backend, no
localStorage) — refreshing the page clears any saved demo cases. A real implementation
would need the offline-first client storage, sync layer, SMS gateway, and clinical
validation described in the companion concept document.
