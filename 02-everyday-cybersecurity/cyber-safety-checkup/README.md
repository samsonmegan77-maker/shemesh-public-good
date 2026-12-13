# Cyber Safety Checkup

A small, free, mobile-friendly self-assessment for everyday digital safety.

## Use it

Open `index.html` in a browser, or serve this folder from a static HTTPS host. On a supported browser, the service worker caches the app shell after the first successful online visit so it can be reopened offline.

**Live site (once deployment succeeds):**  
https://samsonmegan77-maker.github.io/shemesh-public-good/

## What it does

- Asks 12 plain-language questions across accounts, phones, messaging, scams, payments and recovery.
- Gives a tailored list of practical next steps based on the answers.
- Supports printing or saving the result as a PDF.
- Does not ask for identifying information, credentials or contact details.
- Does not send answers to a server or store them in local storage. Refreshing or closing the page clears the answers.

## Important limitations

This is a self-reported awareness checklist, not a technical scan, audit, risk score, certification or guarantee of protection. It cannot inspect device settings or confirm that a control is enabled. A “Yes” answer is not independently verified.

The app is currently English-only. Translation, user testing, accessibility review on low-end Android devices and a broader offline test remain future work.

## Files

- `index.html` — application and interface
- `manifest.webmanifest` — install metadata
- `sw.js` — basic offline app-shell cache
- `icon.svg` — application icon

## Privacy design

Answers remain in page memory only. No analytics, cookies, external JavaScript libraries, account system or network submission is implemented. The app makes no outbound requests except the same-origin service-worker/app-shell requests needed to load and cache itself.

## Licence

No open-source licence is granted by this folder at this stage. See the repository's `RIGHTS-AND-LICENSING.md` before reuse or redistribution.

Version 0.1 · 13 December 2026
