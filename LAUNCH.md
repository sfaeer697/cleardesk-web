# ClearDesk launch checklist

**State as of 2026-12-15**

| | |
|---|---|
| Site | live at **https://getcleardesk.pages.dev** (Cloudflare Pages, free host) |
| Downloads | `cleardesk-web` Releases, stable asset names, `/releases/latest/...` |
| Payments | Polar **production**; site creates a checkout at the live tier ($9 → $14 → $19) |
| App | **v0.1.4** tagged: 14-day Pro trial from the first item, then free limits |
| Domain | not registered. `pages.dev` is the launch host; a custom domain is optional later |

The custom domain was deliberately dropped from the launch path: it was the only
thing blocking the site, and it is not needed to sell. A `pages.dev` address keeps
working after a custom domain is attached, so the buy link baked into the
installers stays valid forever.

## 1. Site: how it is deployed

The Pages project is **`getcleardesk`** and it was created with Direct Upload, not
the GitHub integration. Pushing to `cleardesk-web` does **not** redeploy it.
Deploy manually:

```powershell
cd D:\Indie-Projects\cleardesk-v1\cleardesk-site
npx wrangler pages deploy public --project-name getcleardesk --branch main
```

Secrets live on the project (Production): `POLAR_ACCESS_TOKEN`,
`POLAR_ORGANIZATION_ID`, `POLAR_PRODUCT_ID`, `SITE_URL`,
`POLAR_ENVIRONMENT=production`. Re-set one with:

```powershell
npx wrangler pages secret put SITE_URL --project-name getcleardesk
```

Checks after every deploy:

- [ ] `https://getcleardesk.pages.dev/` returns 200 with styles.
- [ ] `https://getcleardesk.pages.dev/api/pricing` shows `"live": true`, `"sold": 0`,
      `"current.price": 9`.
- [ ] `POST /api/checkout` returns a `polar.sh/checkout/...` URL at $9.
- [ ] `/thanks` renders (Polar's success URL is `/thanks.html`, which Pages
      redirects to the clean URL).

> If `/api/pricing` shows `live: false`, the token or IDs are missing for the
> environment you are looking at. Redeploy after changing a secret.

## 2. Must happen before announcing

- [ ] **Polar → product visibility → Hidden.** It is still `public`; the token
      has no products scope, so this is a dashboard click. Otherwise Polar's own
      storefront can sell at the base $19 and bypass the launch ladder.
- [ ] **One real purchase**: buy at $9 with a real card, confirm the order and the
      `CLEARDESK_` key in Polar, paste the key into the app, confirm Pro unlocks.
- [ ] **Refund it** from Polar and confirm the site returns to 5 of 5 within a
      minute (the ladder counts paid, non-refunded orders).
- [ ] Confirm the three stable download URLs return 200 and match the checksums:

  ```text
  https://github.com/sfaeer697/cleardesk-web/releases/latest/download/ClearDesk-Windows-x64-Setup.exe
  https://github.com/sfaeer697/cleardesk-web/releases/latest/download/ClearDesk-Windows-x64.msi
  https://github.com/sfaeer697/cleardesk-web/releases/latest/download/ClearDesk-macOS-universal.dmg
  ```

- [ ] Install v0.1.4 over v0.1.3 on this PC: add a file, confirm the sidebar says
      **Pro trial · 13 days left**, and that the panel shows the one-time shortcut
      nudge.

## 3. Optional, later: custom domain

Only if it is worth ~$10 and ten minutes:

- [ ] Register the domain (Cloudflare Registrar is least friction).
- [ ] Pages project → **Custom domains → Set up a domain**.
- [ ] Email Routing → forward `support@` to the real inbox.
- [ ] Change the support address in `public/index.html`, `public/thanks.html` and
      `public/site.js`, then redeploy. Site-only change; no app release needed.
- [ ] Leave `BUY_URL` on `pages.dev` so shipped installers never depend on it.

## 4. Launch posts

Prepare once, reuse everywhere. Assets that must exist first:

- [ ] Gallery images, **1270×760** (Product Hunt), 2–4 of them: hero panel,
      workspace window, drag-out, pricing.
- [ ] Square thumbnail, **240×240** (use `app-icon.png`).
- [ ] Social card, **1200×630**, for `og:image` and X.
- [ ] 30-second screen recording (the hero `hero-demo.mp4` works).

Product Hunt:

- [ ] Schedule for **12:01am Pacific**, a Tuesday–Thursday.
- [ ] Tagline (≤ 60 chars), description, topics (`productivity`, `windows`,
      `macos`, `privacy`).
- [ ] First comment written in advance: who it is for, what it does differently
      (no indexing, no account, files never leave the machine), the free trial,
      and the launch price.
- [ ] Reply to every comment in the first six hours.

Uneed, Product Farm, and similar directories:

- [ ] Same tagline, short description, logo, gallery, site URL.
- [ ] Most queue free submissions behind review; submit early.

X:

- [ ] One thread: problem → 20-second clip → free 14-day trial → launch price →
      link. Pin it.
- [ ] Post between 8–10am or 5–7pm in the audience's timezone, not midnight.

Rules:

- Never put the Polar access token in the desktop app or commit it.
- The desktop app only needs the public **Organization ID** and **Benefit ID**.
- Keep Angular `inlineCritical` disabled; Tauri's CSP blocks its inline `onload`
  handler and the packaged app loses its styles.
- `SITE_URL` must be set before the first real sale, otherwise the post-purchase
  redirect leaves the buyer on Polar.
- Cloudflare Pages does not cache Function responses at the edge; `/api/pricing`
  relies on a 60-second in-isolate cache plus a 30-second browser cache.
