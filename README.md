# umutozturk.me

The source of my personal site: **[umutozturk.me](https://umutozturk.me)**.

I'm Umut, a 17-year-old full-stack developer in Ankara. The site shows what I build (web, mobile and desktop) and how to reach me.

[![umutozturk.me, first screen](docs/screenshot.webp)](https://umutozturk.me/en/)

## What's on it

- **Work:** four projects, each with a screenshot, its stack and where it stands today.
  - [Prokayit](https://prokayit.com), a field records platform for maintenance companies.
  - Kapabil, a five-minutes-a-day exam-prep game.
  - My own frosted-glass Linux desktop.
  - PIXEON, an e-commerce site.
- **What I do, my path so far, an FAQ and contact.**
- **Six languages:** Turkish (the original), English, Spanish, Chinese, Hindi and Arabic. Arabic is laid out right to left.

The same server also hosts a few small static pages that live in this repo:

- The landing, privacy, terms and account-deletion pages for Kapabil (`/kapabil/`).
- A privacy policy (`/gizlilik/`).

## How it's built

- **React 18 + TypeScript + Vite.**
  - The only runtime dependencies are React and two self-hosted fonts (DM Sans, IBM Plex Mono).
  - No CSS framework, no UI kit, no analytics SDK.
- **All of the text lives in one file,** [`src/icerik.ts`](src/icerik.ts). Every string is written in all six languages.
- **Every language is prerendered to plain HTML at build time** by [`scripts/onceden-ciz.mjs`](scripts/onceden-ciz.mjs). Each page gets:
  - its own title, description and canonical URL
  - `hreflang` links and Open Graph tags
  - JSON-LD structured data (Person, ProfilePage, projects, FAQ)

  The script also writes `sitemap.xml`. Search engines and link previews get the full page without running JavaScript.
- **No cookies.** A tiny visit counter ([`public/a.js`](public/a.js)) counts a visitor with a hash that is only valid for that day. It skips bots and stores nothing personal.
- **Hosting:** my own VPS behind nginx, with long-lived caching for hashed assets and security headers. The config is in [`sunucu/`](sunucu/).

```
src/
  icerik.ts          all text, projects, FAQ, in six languages
  App.tsx            the page
  site.css           all styles
  entry-server.tsx   server render used by the prerender step
scripts/
  onceden-ciz.mjs    prerenders /, /en/, /es/, /zh/, /hi/, /ar/ + sitemap
public/              images, fonts, static pages (Kapabil, privacy)
sunucu/              nginx config
```

## Run it

```bash
npm install
npm run dev      # local dev server (Vite)
npm run build    # type-check, build, prerender every language into dist/
```

`./deploy.sh` builds and syncs `dist/` to the server. It only works with my SSH setup.

**Adding a language:** add it to `DILLER` in `src/icerik.ts` and fill in that language in every text field. The build takes care of the page, `hreflang` and the sitemap.

## License

© 2025-2026 Umut Öztürk. All rights reserved.
- The code is public to read and learn from.
- The text, photos, CV and certificates are mine; please don't reuse them.

## Contact

[umutozturk.me](https://umutozturk.me/en/#iletisim) · [GitHub](https://github.com/HIMURAw) · [LinkedIn](https://www.linkedin.com/in/umutttt)
