# MAIN PORTFOLIO — Sector Landing Pages (Vercel-ready)

Six professional landing page concepts, one per sector, as plain static
HTML/CSS/JS. **No build step, no framework, no server, no API keys** — the
folder deploys to Vercel exactly as it is.

| Page | Sector | Fictional business | Offer |
|---|---|---|---|
| `dental/` | Dental clinic | Lumen Dental Studio | New-patient check-up |
| `medspa/` | Medspa / aesthetics | Velvet Skin Atelier | Consultation booking |
| `hvac/` | HVAC / home services | NorthPeak Air & Heat | Free AC inspection |
| `real-estate/` | Real estate | Harbor & Vine Realty | Private viewing |
| `gym/` | Gym / fitness | Forge Athletics | Free first session |
| `short-let/` | Short-let / hospitality | Palm Court Residences | Direct booking enquiry |

`index.html` at the root is a gallery linking all six.

**v2 redesign (2026-12-26):** after review that v1 pages looked too similar,
each page was rebuilt as its own design system with real photography
(Unsplash, every URL verified live) and a signature interactive element —
dental smile-concern selector, medspa before/after slider + consult quiz,
HVAC instant quote estimator, real-estate listing filter + mortgage
calculator, gym class timetable + pricing toggle, short-let booking widget
with 50% deposit maths. Research behind each design: `DESIGN-RESEARCH.md`.
Each page is now self-contained (inline CSS/JS); `assets/` from v1 is no
longer used. Fonts load from Google Fonts with system-font fallbacks.
Photos are concept imagery — swap in the client's own consented photos
before live use.

Every business is fictional and labelled **MAIN PORTFOLIO concept** with a
small badge and a footer disclosure ("MAIN PORTFOLIO concept — fictional
business created to showcase design & automation"). Inside that frame each
page reads as a complete site for its named fictional company. There are no
invented testimonials, ratings, review counts, years-in-business or results
claims.

> **Fictional details — swap before any real use.** Addresses, (555) phone
> numbers, `.example` email addresses, opening hours, coach/unit names,
> membership prices, nightly rates, cleaning fees, deposit terms and
> policies on these pages are fictional details written for the named
> fictional companies. Before a page is used for a real client, replace
> every one of them with that client's real, verified details (address,
> phone/WhatsApp number, email, hours, prices, policies) and swap in the
> client's own consented photos. Remove the MAIN PORTFOLIO concept badge
> and footer disclosure **only** when the page becomes a real client's
> live page — never while it is still a portfolio concept.

## Deploy to Vercel

**Option A — drag & drop (fastest):**
1. Go to https://vercel.com/new and sign in.
2. Drag this whole folder (or the zip) onto the deploy area.
3. Framework preset: **Other**. Build command: *none*. Output directory: *leave default/root*.
4. Click **Deploy**. You get a live `*.vercel.app` URL in under a minute.

**Option B — Git import:**
1. Push this folder to a GitHub repo.
2. Vercel → **Add New → Project** → import the repo.
3. Framework preset **Other**, no build command. Deploy.
   Every future push redeploys automatically.

**Option C — Vercel CLI:**
```bash
npm i -g vercel
cd main-portfolio-landing-pages
vercel        # first run links/creates the project
vercel --prod # production deploy
```

`vercel.json` is already included (`cleanUrls`, `trailingSlash: false`), so
URLs look like `/dental` instead of `/dental/index.html`.

## Connect your own domain
1. In the Vercel project: **Settings → Domains → Add** and enter your domain
   (e.g. `portfolio.yourdomain.com` or the root domain).
2. Vercel shows the DNS record to add at your registrar (usually a CNAME to
   `cname.vercel-dns.com`, or an A record for a root domain).
3. Add the record, wait for verification (minutes to a few hours). HTTPS is
   issued automatically.

## Wire the forms to GoHighLevel

**Honest status: the forms do not send anywhere until wired.** Each form
validates input and shows a success message only; no enquiry is delivered
until you paste a GoHighLevel URL into `window.PAGE_CONFIG.ghlFormUrl` as
below. To make a page live for a client:

1. In GoHighLevel, create a **Form** (Sites → Forms) or an **Inbound
   Webhook** workflow trigger (Automation → Workflows → trigger: Inbound
   Webhook), and copy its URL.
2. Open that sector's `index.html`, find the marked CONFIG block near the
   bottom, and paste the URL:
   ```html
   <script>
   window.PAGE_CONFIG = { ghlFormUrl: "https://services.leadconnectorhq.com/hooks/..." };
   </script>
   ```
3. Redeploy. Submissions now POST as JSON with fields: `name`, `phone`,
   `email`, `interest`, `preferred_time`, `message`, plus `page` and
   `submittedAt`. Map those fields in the GHL workflow (create/update
   contact, add tag, start follow-up).
4. Alternative: replace the whole `<form>…</form>` with a GoHighLevel form
   embed code if you prefer GHL's native form handling.

Then replace the fictional details on the page — (555) phone/WhatsApp
numbers, `.example` emails, fictional addresses, opening hours, prices,
rates and policies (see the fictional-details note near the top) — with
the client's real details, and add real, permissioned reviews only if the
client supplies them. Remove the MAIN PORTFOLIO concept badge and footer
disclosure only when the page becomes a real client's live page.

## Local preview
```bash
cd main-portfolio-landing-pages
python3 -m http.server 8000
# open http://localhost:8000
```
