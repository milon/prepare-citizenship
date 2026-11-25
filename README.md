# Prepare Citizenship

A static study site for the Canadian citizenship test: original chapter summaries, flashcards, practice quizzes, and a 20-question mock exam. Progress stays on the device. After the first load it works offline.

**Study here:** [preparecitizenship.ca](https://preparecitizenship.ca/)

This project is not affiliated with Immigration, Refugees and Citizenship Canada. Questions are original paraphrases for practice, not the real test bank. For the official material, use *[Discover Canada](https://www.canada.ca/en/immigration-refugees-citizenship/services/canadian-citizenship/test/study.html)* or the [PDF](https://www.canada.ca/content/dam/ircc/migration/ircc/english/pdf/pub/discover.pdf).


## Develop

Requires Node 26.13 (LTS) or newer.

```sh
npm install
npm run dev
```

```sh
npm run build     # validates the question bank, type-checks, then builds
npm run preview   # serves `dist/` (needed to try the service worker)
```

The live site is `https://preparecitizenship.ca`. GitHub Pages still builds from `main`; `milon.github.io/prepare-citizenship/` and `milon.im/prepare-citizenship/` redirect to the custom domain.

Offline copies update the next time the app is opened **while online**. The service worker checks on load, when the tab becomes visible, when the network returns, and every 30 minutes while the app stays open. In Cloudflare, bypass cache for `/sw.js`, `/workbox-*.js`, and `/manifest.webmanifest` so those checks are not served a stale worker.

A downloaded update installs but waits instead of reloading the page, so a mock exam in progress survives. It takes over on the next page load (`src/pwa.ts` hands off on `pagehide`), or immediately from **Settings → App version → Check for updates**. The build stamp shown there comes from `__BUILD_ID__` in `astro.config.mjs`, which is the quickest way to confirm which build a device is actually running.

A hard refresh bypasses the service worker by browser design, so with no connection it shows the browser's error page rather than the offline copy. A normal reload uses the cache and works offline.

## Content

| Path                       | What it is                                                    |
|----------------------------|---------------------------------------------------------------|
| `src/content/questions/`   | One JSON file per chapter                                     |
| `src/content/chapters/`    | Original summaries (Markdown)                                 |
| `src/content/current.json` | Office-holders (`lastVerified`, PM, GG, Speaker, Head of State, party) |
| `src/content/flashcards/`  | Extra recall cards that are a poor fit as MCQs                |

Questions that name current officials use `{{primeMinister}}`-style tokens and a `currentFactKey` instead of hard-coding names. Update `current.json` when those offices change, then bump `lastVerified`.

`npm run validate:content` checks unique ids, option shapes, exactly one correct option, explanations, chapters, and sources. It also runs as part of `npm run build`.

## Privacy

No accounts, no ads, no backend. Study progress never leaves the browser unless the user exports it. [Cloudflare Web Analytics](https://www.cloudflare.com/web-analytics/) counts visits (pages and referrers), not quiz or flashcard data. The contact form on the FAQ page posts to [Formspree](https://formspree.io).

## License

Site code is in this repository. *Discover Canada* remains Crown copyright; this project does not reproduce that text.

