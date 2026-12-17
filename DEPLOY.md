<!--
  COVE document template
  Palette: Navy #1B2A4A · Coral #FF6B6B · Cream #FDFBF7 · Sand #F5E6D3
           Blush #FFD9D9 · Sage #A8C3A0 · Charcoal #2E2E2E
  Web fonts: Poppins for display, Nunito for body. Markdown uses system
  fallbacks — this document must look branded without images or web fonts.
  Replace REPLACE_DOMAIN and REPLACE_EMAIL once the real values are known;
  see "Before you submit anything" (§8).
-->

<p>
  <strong>COVE</strong><br>
  <em>A digital sanctuary for two — Any distance. Your world, together.</em>
</p>

# Publishing the COVE website on Cloudflare Pages — Free

> **Private by design.** This guide covers the static COVE website only
> (marketing site + Privacy Policy). The COVE app itself is not hosted
> here. Cloudflare Pages is enough for this site — no server code, no
> paid plan, and no separate database are required.

COVE is a private AR space for long-distance couples to share voice notes
and gestures, plan reunions, decorate together, and grow a garden of
memories. This handbook takes that website from a local build to a live,
HTTPS-enabled address on **Cloudflare Pages (Free)** — and keeps it
professional after launch: verified, indexed correctly, and easy to roll
back.

## Contents

- [1. The decision, in one minute](#1-the-decision-in-one-minute)
- [2. What you need before you start](#2-what-you-need-before-you-start)
- [3. Verify locally first](#3-verify-locally-first)
- [4. Option A — Git integration (recommended)](#4-option-a--git-integration-recommended)
- [5. Option B — Direct upload with Wrangler (fallback)](#5-option-b--direct-upload-with-wrangler-fallback)
- [6. Build settings & environment variables](#6-build-settings--environment-variables)
- [7. Custom domain (optional, hosting stays free)](#7-custom-domain-optional-hosting-stays-free)
- [8. Before you submit anything — replace the placeholders](#8-before-you-submit-anything--replace-the-placeholders)
- [9. Search engines & AI discovery](#9-search-engines--ai-discovery)
- [10. Android App Links (deep-link fix)](#10-android-app-links-deep-link-fix)
- [11. Store buttons](#11-store-buttons)
- [12. Headers & caching](#12-headers--caching)
- [13. Post-deploy verification checklist](#13-post-deploy-verification-checklist)
- [14. Troubleshooting](#14-troubleshooting)
- [15. Rollback & updates](#15-rollback--updates)
- [16. Brand appendix](#16-brand-appendix)

---

## 1. The decision, in one minute

| Question | Answer |
| --- | --- |
| Which Cloudflare product? | **Cloudflare Pages (Free plan)** — built for static sites like this Vite/React build. |
| What gets deployed? | The output of `npm run build` — the `dist/` folder. Nothing else. |
| Do I need Workers Paid, R2, or a VPS? | **No.** There is no server code in this site. Do not add paid products for hosting alone. |
| What do I get for free? | A `https://<project>.pages.dev` address (§4) — or your own custom domain (§7) — automatic HTTPS, unlimited static requests/bandwidth on the free plan, and preview deployments for branches. Confirm current limits in the dashboard at deploy time; do not hardcode them in planning documents. |
| Git or upload? | **Git integration (§4) as the primary path** — every push redeploys, and rollback is one click. Direct upload (§5) is the fallback. Pick one; do not mix both for production. |
| Does a custom domain cost extra hosting fees? | No. Attaching a domain you already own to Pages is free. Registering the domain itself is a separate cost with a registrar. |

> **Rule of thumb:** if the dashboard and this document ever disagree on
> limits or settings names, trust the dashboard — it reflects your
> account's current plan.

## 2. What you need before you start

- [ ] A **Cloudflare account** (free tier is enough).
- [ ] **Node.js 22** locally — this repo pins it in `.nvmrc` and
      `.mise.toml`, and Vite 8 needs a modern Node. Check with
      `node --version`.
- [ ] Dependencies installed: `npm install` (this repo ships both
      `package-lock.json` and `pnpm-lock.yaml`; the build script is plain
      `vite build`, so `npm` commands in this guide work as written).
- [ ] A **decision on the production host**: either the free
      `*.pages.dev` subdomain Cloudflare assigns, or a custom domain
      (§7). Everything in §8 depends on this decision — make it once,
      before submitting anything to search engines or app stores.
- [ ] A **real, monitored contact inbox** for the Privacy Policy
      (`REPLACE_EMAIL`). The live `/privacy/` URL is what you paste into
      Play Console and App Store Connect, so this inbox will receive
      real privacy requests. Do not launch with a placeholder.
- [ ] For §10 only: the app's real **SHA-256 signing fingerprint(s)**
      from Play Console / your signing key (`REPLACE_SHA256`).

No secrets are needed to deploy this site. Never commit `.env` files,
Supabase keys, tokens, or store credentials to the repo (§6).

## 3. Verify locally first

Never debug a production deploy that a local build would have caught.
This site is generated through Figma Make: the page title, description,
favicon, and social image come from `.figma/make/site.json` at build
time, so always verify the **built** output, not just the source.

```bash
npm run build
```

Then confirm these files exist in `dist/`:

| File | Why it matters |
| --- | --- |
| `dist/index.html` | The site itself. Open it and check the `<title>`, meta description, and JSON-LD survived the build. |
| `dist/privacy/index.html` | The live Privacy Policy at `/privacy/` — required by both app stores. |
| `dist/favicon.png`, `dist/og-cover.png` | Browser tab icon and social-share image. |
| `dist/robots.txt`, `dist/sitemap.xml`, `dist/llms.txt` | Search-engine and AI-discovery files (§9). |
| `dist/_headers`, `dist/_redirects` | Cloudflare security/cache headers and the SPA fallback (§12). |
| `dist/.well-known/assetlinks.json` | Android App Links verification (§10). Ships with placeholder fingerprints until §10 is completed. |

Smoke test:

```bash
npm run preview
```

Open the local preview and check: the page renders (no blank hero, no
console errors), the header and cover are styled, and `/privacy/` loads
as the standalone policy page — not as the app shell. Stop here and fix
anything that fails locally before touching Cloudflare.

## 4. Option A — Git integration (recommended)

For: automatic deploys on every push, preview deployments per branch,
and one-click rollback (§15).

1. Push this folder to GitHub or GitLab. (The folder is not yet a Git
   repository from the editor's point of view — initialise and push it
   first.)
2. Go to the [Cloudflare dashboard](https://dash.cloudflare.com) →
   **Workers & Pages → Create → Pages → Connect to Git**, and select
   the repository.
3. Use exactly these build settings (see §6 for the full table):
   - **Framework preset:** Vite
   - **Build command:** `npm run build`
   - **Build output directory:** `dist`
   - **Root directory:** repo root (this folder)
   - **Production branch:** `main`
   - **Environment variable:** `NODE_VERSION=22`
4. Deploy. Cloudflare builds the site and gives you a production
   address: `https://<project>.pages.dev`.
5. Run the full verification checklist (§13) against that address
   **before** attaching any custom domain or submitting to search
   engines.
6. From now on, production changes ship by merging to `main`. Preview
   deployments are created for other branches automatically — never
   submit a preview URL to search engines or app stores.

> Only the people who own the Cloudflare project should be able to
> merge to the production branch. A push to `main` is a production
> deploy.

## 5. Option B — Direct upload with Wrangler (fallback)

For: a one-off deploy without connecting Git. Prefer §4; use this only
when Git is not available yet.

```bash
npm run build
npx wrangler pages deploy dist --project-name cove
```

Or drag the built `dist/` folder into **Pages → Upload assets** in the
dashboard.

Notes:

- The project name must exist and match. `wrangler.toml` sets
  `name = "cove"` and `pages_build_output_dir = "dist"`. If the
  dashboard project has a different name, Wrangler deploys fail with
  "project not found" — create the Pages project first, or align the
  names. Do not maintain two project names.
- A manual upload does not auto-deploy on future changes. Every update
  is a new `npm run build` + deploy command. Keep the last-known-good
  `dist/` until the new deploy passes §13 — it is your manual rollback.
- `npm run deploy:pages` in `package.json` runs exactly the two
  commands above.

## 6. Build settings & environment variables

| Setting | Value | Notes |
| --- | --- | --- |
| Framework preset | Vite | Matches this repo. |
| Build command | `npm run build` | Runs `vite build`; there is no separate typecheck step in the build script. |
| Build output directory | `dist` | Must match `pages_build_output_dir` in `wrangler.toml`. A wrong value is the most common cause of a blank page (§14). |
| Root directory | `/` (repo root) | This folder. |
| Production branch | `main` | Merges to this branch deploy to production. |
| `NODE_VERSION` | `22` | **Build-time only, Production + Preview scope.** Not a secret. Also pinned by `.nvmrc`. |
| Runtime environment variables | *(none)* | This static site needs **no runtime secrets and no `VITE_*` keys today**. If a future feature needs one, add it in the dashboard — never in the repo. |

`wrangler.toml` (repo root) is the source of truth for direct/Wrangler
deploys:

```toml
name = "cove"
pages_build_output_dir = "dist"
compatibility_date = "2026-12-16"
```

Keep `name` identical to the dashboard Pages project. Update
`compatibility_date` only deliberately, when you change deploy tooling.

## 7. Custom domain (optional, hosting stays free)

Use a custom domain when COVE has one. Hosting on Pages stays free;
only the domain registration (with any registrar) costs money.

1. In the dashboard: your Pages project → **Custom domains → Set up a
   custom domain**, and enter `REPLACE_DOMAIN`.
2. Follow the dashboard's DNS prompts. If the domain's DNS is already
   on Cloudflare, Pages adds the records it needs — let it; do not
   hand-create conflicting `A`/`CNAME` records for the same hostname.
3. Decide the canonical host (apex vs `www`) and add the opposite as a
   redirect to it, so only one address gets indexed.
4. Wait until the status shows **HTTPS active**, then enable
   **Always Use HTTPS** (SSL/TLS settings for the zone).
5. Re-run §13 against the custom domain. Your `*.pages.dev` address
   stays live afterwards — that is expected — which is why the
   canonical references in §8 must point at the custom domain, not
   both hosts.

Until this step is done, `https://<project>.pages.dev` is the
production host. Either way, complete §8 exactly once, for the final
host, before §9 and §10.

## 8. Before you submit anything — replace the placeholders

The repo ships with example placeholders (`cove.app`,
`privacy@cove.app`) so nothing real is invented in version control.
They must never reach search engines or app-store forms. After the
final host and inbox from §2/§7 are known:

| Token | Replace with | Where |
| --- | --- | --- |
| `REPLACE_DOMAIN` | Your final host, e.g. `cove.pages.dev` or your custom domain | `public/robots.txt` (Sitemap line), `public/sitemap.xml` (both `<loc>` values), `index.html` (canonical / `og:url` / JSON-LD `url` — add these once the host is final; they are deliberately absent while the host is a placeholder) |
| `REPLACE_EMAIL` | The real monitored inbox | Every `privacy@…` occurrence in `public/privacy/index.html` (contact section, rights section, and the page's head comment) |
| `REPLACE_SHA256` | Real SHA-256 fingerprint(s) | `public/.well-known/assetlinks.json` — see §10 |
| `REPLACE_BAIDU_CODE` | Baidu verification code | The commented meta tag in `index.html` `<head>` — see §9 |
| `REPLACE_STORE_URL` | Live store listings | `StoreButtons` in `src/showcase-sections.tsx` — see §11 |

In the current repo those values ship as the example placeholders
`cove.app` / `privacy@cove.app` — that example string is the token to
hunt. Then prove it, from the repo root, before redeploying:

```powershell
Select-String -Path (Get-ChildItem -Recurse -File -Include *.ts,*.tsx,*.html,*.txt,*.xml,*.json,*.md).FullName -Pattern 'cove\.app','REPLACE_' -List
```

(In interactive shells: `grep -rnE 'cove\.app|REPLACE_' --include='*.ts' --include='*.tsx' --include='*.html' --include='*.txt' --include='*.xml' --include='*.json' .` —
this guide itself mentions the placeholder strings while teaching you
to hunt them; zero hits are required in `dist/` and in the files above,
not in this paragraph.)

Rebuild, redeploy (§4 or §5), and re-run §13. Only now are §9 and §10
safe to complete. **Changing the domain a second time later breaks
App Links and the store privacy URL — treat the §8 replacement as a
one-time, deliberate launch step.**

Also verify the built `<title>`, description, `theme-color`, favicon,
Open Graph/Twitter tags, and JSON-LD in `dist/index.html`. These are
injected from `.figma/make/site.json` at build time; if a Figma
rebuild ever drops them, fix `site.json`, not the built HTML.

## 9. Search engines & AI discovery

Already included in this repo — your job is to verify and submit:

- `index.html` (via `site.json`): title/description, robots meta,
  theme-color, JSON-LD (`SoftwareApplication`, `FAQPage`, `WebSite`).
  Keep the JSON-LD FAQ in sync with the visible FAQ on the page.
- `public/robots.txt`: allows Google/Bing, **Baidu**, and AI crawlers
  (GPTBot, ChatGPT-User, ClaudeBot, PerplexityBot).
- `public/sitemap.xml`: `/` and `/privacy/`.
- `public/llms.txt`: plain-language product facts for AI answer
  engines. Keep it aligned with the shipped app — no prices, dates, or
  features that are not live.

Submission steps (after §8, on the final host only):

1. **Google Search Console** — add the property, verify ownership,
   submit `https://REPLACE_DOMAIN/sitemap.xml`, and request indexing
   for `/` and `/privacy/`.
2. **Bing Webmaster Tools** — same sitemap.
3. **Baidu 资源平台 (ziyuan.baidu.com)** — add the site, paste your
   verification code into the commented `baidu-site-verification` meta
   tag in `index.html` (`REPLACE_BAIDU_CODE`), **redeploy**, then
   verify and submit the sitemap.

## 10. Android App Links (deep-link fix)

The Android app uses **verified HTTPS App Links** on the final host
(`/auth-callback`, `/pair`) instead of custom URL schemes. Until the
real fingerprint is in place, verification will (correctly) fail —
never tell users or stores that App Links are verified before step 4.

1. Lock the final host (§7/§8). Do not start this section against a
   `*.pages.dev` address you plan to replace.
2. In Play Console, copy the app signing key's **SHA-256 fingerprint**
   and set it in `public/.well-known/assetlinks.json`
   (`REPLACE_SHA256`; the repo ships placeholder zeros, package
   `com.cove.home3d`).
3. In the Supabase dashboard → **Authentication → URL Configuration →
   Redirect URLs**, replace any `cove://auth-callback` entry with
   `https://REPLACE_DOMAIN/auth-callback`.
4. Redeploy this site (§4/§5) so `/.well-known/assetlinks.json` is live,
   confirm it in §13 (valid JSON, JSON content type — not the SPA
   fallback HTML), then rebuild and reinstall the app and test a real
   link.

## 11. Store buttons

The Google Play / App Store buttons on the site are intentionally
**disabled "Coming soon" placeholders** (`StoreButtons` in
`src/showcase-sections.tsx`). They become real only when listings are
live: add the store URLs (`REPLACE_STORE_URL`) there, enable the
buttons, and redeploy. Until then, keep them disabled — a button that
goes nowhere costs more trust than an honest "Coming soon".

## 12. Headers & caching

`public/_headers` ships with the build and applies on Cloudflare Pages:

- **Security (all routes):** `X-Content-Type-Options: nosniff`,
  `Referrer-Policy: strict-origin-when-cross-origin`,
  `X-Frame-Options: SAMEORIGIN`, a restrictive `Permissions-Policy`
  (`camera`, `microphone`, `geolocation`, `payment` off — a marketing
  site needs none of them), and a Content-Security-Policy that allows
  only `'self'` plus Google Fonts. Do not loosen the CSP to silence a
  console warning without understanding what it is asking for.
- **Caching:** hashed build assets under `/assets/*` are cached for a
  year (`immutable`) — a new deploy ships new filenames, so visitors
  always get the new build. HTML must revalidate
  (`max-age=0, must-revalidate`); text/XML discovery files cache for an
  hour with stale-while-revalidate.
- `public/_redirects` (`/* /index.html 200`) is the SPA fallback.
  Existing static files such as `/privacy/` and
  `/.well-known/assetlinks.json` are served first on Pages — verify
  their actual content and content-type after deploy (§13) instead of
  assuming, and do not "fix" the fallback blindly.

Verify headers after deploy, e.g.:

```bash
curl -I https://REPLACE_DOMAIN/
curl -I https://REPLACE_DOMAIN/assets/<hashed-file>.js
```

## 13. Post-deploy verification checklist

Run this against the production host after **every** deploy. All boxes,
every time — it takes two minutes.

**Pages**

- [ ] `/` loads with the COVE cover phone, header, and footer; no blank or unstyled page.
- [ ] `/privacy/` loaded **directly** (fresh tab / paste the URL) shows the standalone Privacy Policy — not the app shell.
- [ ] In-page navigation works: Features, Made for two, Inside COVE, How it works, Privacy, Cove+, FAQ.
- [ ] Store buttons are still disabled "Coming soon" (until §11 is done).

**Discovery & assets**

- [ ] `/llms.txt`, `/robots.txt`, `/sitemap.xml` load and use the final host (no placeholders).
- [ ] `/.well-known/assetlinks.json` returns valid JSON with a JSON content type (not HTML).
- [ ] Favicon and the OG/social image load; sharing the URL in a chat shows the COVE card.
- [ ] Page source: correct `<title>`, meta description, theme-color, and JSON-LD in the *built* page.

**Platform**

- [ ] HTTPS is active on the `pages.dev` host **and** (if attached) the custom domain; Always Use HTTPS is on.
- [ ] `curl -I` shows the §12 security headers on `/` and long-lived caching on an `/assets/` file.
- [ ] Browser console is clean on desktop and on a narrow/mobile viewport; layout holds up.
- [ ] No placeholder domain or inbox is visible anywhere on the live site.

## 14. Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Build fails in Cloudflare, works locally | Wrong Node version for Vite 8 | Set `NODE_VERSION=22` (§6) and redeploy. |
| Blank page after a "successful" deploy | Wrong build output directory | It must be `dist` (dashboard **and** `wrangler.toml`). |
| Title/meta blank or generic | Figma site config not applied | Inspect built `dist/index.html`; fix `.figma/make/site.json`, rebuild (§3/§8). |
| Refreshing `/privacy/` shows the app | SPA fallback serving the shell | Check what `dist/privacy/` contains and the live content-type first (§12); static files should win. |
| `assetlinks.json` returns HTML | A fallback/redirect is intercepting it | Verify the file is in `dist/.well-known/` and check the live content-type (§10/§13). |
| Wrangler: "project not found" / not logged in | Pages project doesn't exist yet, or name mismatch | Create the project in the dashboard first; align `name` in `wrangler.toml` with the dashboard (§5/§6). |
| Custom domain stuck on "pending" | DNS/SSL not active yet | Wait for HTTPS to activate; don't resubmit or hand-edit DNS mid-flight (§7). |
| Search console can't verify | Verification tag not deployed, or wrong host | §8 first, then §9 — verify against the final host only. |
| Old content after deploy | HTML cached somewhere it shouldn't be | Confirm the §12 HTML `Cache-Control`, then hard-refresh; hashed assets bust themselves. |

## 15. Rollback & updates

**Rollback (Git path):** Pages dashboard → your project →
**Deployments** → pick the last known-good production deployment →
**Rollback**. It is instant, needs no rebuild, and does not touch DNS.

**Rollback (direct-upload path):** redeploy the saved last-known-good
`dist/` (§5), or fix forward with a new upload.

**Rollback does not revert:** your custom-domain/DNS setup, Supabase
redirect URLs, or `assetlinks.json` fingerprints. If a bad deploy
included §8/§10 changes, revert those commits and settings explicitly.

**Day-to-day updates:** change content → `npm run build` (§3) → merge
to `main` (Git path) or `npm run deploy:pages` (upload path) → run §13.
Every deploy is a new Pages deployment; hashed assets make cache-busting
automatic. Never edit files inside `dist/` by hand — it is generated.

## 16. Brand appendix

For anyone touching this document or the site. Keep it short, warm, and
factual — COVE copy is quiet by design.

**Lockup**

> **COVE**
> *A digital sanctuary for two*

- Tagline, exactly: **Any distance. Your world, together.**
- Descriptor, exactly: **A digital sanctuary for two**
- Use **COVE** in all caps in visible copy, headings, and metadata.
  `Cove+` is the only exception (the subscription tier). Lowercase
  `cove` is for code identifiers only (`cove`, `.cove-mark`).
- Feature names, capitalised consistently: Voice **Echoes**, **Memory
  Garden**, **Memory Timeline**, **Travel Wall**, **Photo Booth**, **Us**.
- The mark is two overlapping oval loops leaning in opposite
  directions — coral over navy on light grounds, white second loop on
  navy. In text, describe it; never draw a substitute logo.

**Colour** (canonical hex; CSS variables in `src/index.css` use the
same values)

| Role | Hex | Use |
| --- | --- | --- |
| Navy | `#1B2A4A` | Primary ground, headings, theme-color |
| Coral | `#FF6B6B` | Primary actions and accents; avoid for small body text on cream |
| Sand | `#F5E6D3` | Soft surfaces and form backgrounds |
| Cream | `#FDFBF7` | Page background |
| Blush | `#FFD9D9` | Gentle highlights and gradients |
| Sage | `#A8C3A0` | Growth/selected states, paired with navy text |
| Charcoal | `#2E2E2E` | Body text on light grounds |

**Type:** Poppins (500–700) for display, headings, and buttons; Nunito
(400–700) for body. Markdown documents render in system fonts — that is
expected, not a brand failure.

**Voice**

- Use: *private, together, for two, your person/partner, shared or
  miniature home, pinned to real spots, leave traces, grow, quiet,
  calm, plainly, local-first, on-device, private by design.*
- Avoid (except in explicit negations like "No chat — by design"):
  *chat, messaging, feed, social network, followers, audience*, hype
  words (*revolutionary, disruptive, supercharge*), and internal
  vocabulary on consumer surfaces (*HUD, spec, prototype, screen
  states, S01–S20*).
- Approved lines: "Any distance. Your world, together." · "Your world
  is yours. Full stop." · "Camera frames are processed locally and
  never leave your phone." · For this guide: "Cloudflare Pages is
  enough for this static site. No server code is required."
- Never invent a domain, inbox, price, date, statistic, or store link
  in copy or docs. Use the `REPLACE_…` tokens until the real value is
  verified.

---

**COVE — A digital sanctuary for two**
Any distance. Your world, together.

*Local-first · On-device AR · Voice, not chat*
