# Maserati – FaSTLAne 2030 / Maserati Day – media service

Copy of `stellantis-media/` adapted for the Maserati press kit (10 December 2026, English only).
How the whole thing works: `../PRESSKIT-PLAYBOOK.md` and `../stellantis-media/README.md`.

- Site: https://www.maserati-day-2026-modena.com (Webflow duplicate of "Stellantis Mondial Auto Paris 2026")
- Worker / bucket: `mas26-media` (planned URL https://mas26-media.toolpress.workers.dev, upload at `/upload/`)
- The Stellantis "brands" are the 6 **models**, in this order: Concept, Grecale, GranTurismo, GranCabrio,
  MCPura, GT2 Stradale (Events items, `sort-order` 1–6). The Press Kit Manager calls them "Modelli".
- Top row: Maserati logo + the 6 model names (the "Logo" field of a model takes the render when it exists).
- Contacts: HQ only, no tabs; new contacts get the HQ Markets item by default.
- No "Info" link in the navbar. Embargo notice on every page and on the gate:
  "Contents under embargo until 10/12/2026 7:00 p.m."
- Storage keys: gate `mas26_access`, cookie `mas26_consent`.

## Webflow IDs

Site `6b045175d646a29758a3b1b6` ("Copy of Stellantis Mondial Auto Paris 2026", workspace `66cfb3b0e610bf8a12df2fb9`).
Collections (prefix `6b045175d646a29758a3b`): Events `…1a5`, Markets `…1a6`, Contacts `…1a7`, All Documents `…1a8`.
Pages: Home `…18d`, Models (`/models`, was Brands) `…195`, Contact `…198`, Events Template `…194`,
All Documents Template `…199`, Cookie `…19c`, Privacy `…19d`, Terms `…19e`, 404 `…19f`.
Items: main event `…25d` (slug `fastlane-2030-maserati-day`), Markets "Maserati HQ" `…269`;
models `concept`, `grecale`, `granturismo`, `grancabrio`, `mcpura`, `gt2-stradale` (sort-order 1–6).

## Status (23 Nov 2026): staging only, domain NOT connected

Staging: https://fastlane-2030-maserati-day-2026.webflow.io (rename the subdomain in Webflow).
Gate and upload password: temporary. Colours: option 3 (night blue `#131B2C`, red `#B3121F`), draft to be confirmed.
Worker deployed: https://mas26-media.toolpress.workers.dev (bucket `mas26-media`).

Open points:

| What | Where |
| --- | --- |
| No password page on the site (removed 25 Nov 2026, client decision; code kept in `site/webflow-code/password-gate.html`). Embargo notice stays until 10/12/2026 19:00. Final `UPLOAD_PASSWORD` for the Manager still to set | `site/webflow-code/site-head.html`, worker secret |
| Colour confirmation; light tint `#2536831a` still on a few badge styles in Webflow | Webflow variable `BrandColor`, code files, `public/*.css` |
| Model covers (now the event key visual as placeholder), descriptions, renders for the models row | Events items (`event-key-visual`, `event-description`, `logo`) |
| Changes of 26 Nov: home title = "Press Kit" + Maserati Day logo image (`site/logo/maserati-day-logo.png`, style `hero-day-logo`); new Events item "Maserati Day" (slug `maserati-day`, sort-order 0, logo in the row) = general page where everything is uploaded; no static Maserati logo / divider in the models row; market chip removed from the model template; "Media Site" removed from the model pages (`media-site-link` emptied on all items) and added to the navbar as a plain link (URL https://www.media.stellantis.com/em-en/maserati, not verified) | Webflow, `site/webflow-code/site-head.html` |
| Home hero, option C (chosen 26 Nov): centred, "PRESS KIT" as small label, Maserati Day logo as the title, feature rows hidden; done with page-level head CSS on Home; intro sentence without the slash. The three options are in `site/qa/home-options/` | Webflow Home head code, `site/webflow-code/home-head.html` |
| Client change list of 30 Nov (`MDAY_sito_modifiche.pdf`): home intro sentence removed; event title hidden on the home card; event description = "The event, held in Modena, …"; embargo 5:00 p.m. (strip + switch-off time 17:00 CET); "FaSTLAne" removed everywhere (texts, tab titles, footer, uploader; URLs/slugs unchanged); Maserati Day shown as text only in the models row (no second logo). Contacts order/job title: done by Vivido by hand. Site moved to workspace `632ad296018137b9642946f5`: the Webflow API token of the worker is no longer valid, a new one is needed (`wrangler secret put WEBFLOW_TOKEN`) | Webflow, `site/webflow-code/*`, worker |
| Footer: added "YouTube ->" (https://www.youtube.com/@maserati) after Facebook, 30 Nov | Webflow footer component |
| Embargo strip removed from the site head code on 2 Dec at the client's request (kept in `site/webflow-code/embargo-strip.html`) | Webflow site head code |
| 7 Dec: Press Kit Manager – **move files** between documents ("Sposta" on each file, multi-select; worker route `POST /api/admin/move`, copy → check → delete, sub-folders kept, 4.9 GB limit) and **line breaks in the model description** (text box in the Manager; stored as space + U+2063 because the Webflow field is single-line; shown as a real break by the site script `site/webflow-code/line-breaks.js`, registered in Webflow as site script `maseratibreaks`, header) | worker, `public/upload/*`, `wrangler.jsonc` (`multiline`) |
| Models: 7 items since 25 Nov (MCXtrema added last, sort-order 7, with render, cover and sample documents). Renders on all models except Concept (render still missing). Known small defect: on phones the row does not scroll to the selected model when it is the last one (the scroll position is computed before the renders load) | Events items, `site/webflow-code/site-head.html` |
| Decisions of 25 Nov: colour option 3 with the event key visual; home title = "Press Kit" + small "FaSTLAne 2030" + large "Maserati Day", no slash (styles `hero-fastlane`, `hero-maserati-day`); main event name "FaSTLAne 2030 Maserati Day". The slash is still in the footer, tab titles, password page and intro sentence | Webflow |
| SAMPLE CONTENT for the mockup (25 Nov), to delete before going live: 18 documents ("<Model> – Photo gallery / Video / Press release", description "Sample … for the mockup."), 3 contacts "Name Surname (sample)", model descriptions starting with "Sample text:" | Press Kit Manager |
| Key visual at full quality (now the 2000 px copy from chat) | `site/covers/`, `public/upload/cover*.webp`, `og.jpg` |
| Favicon / touch icon: added by the registered site script `maseratiicons` (header), files served by the worker (`/upload/favicon-32.png`, `/upload/apple-touch-icon.png`). Still worth uploading `site/favicon/*` in Site settings → General → Icons | `site/favicon/` |
| Legal pages: see `site/webflow-code/legal-pages.md` | Webflow |
| `test/e2e.mjs` passed against the live service (`BRAND=grecale BRAND_NAME=Grecale LEGACY=0`); mock fixtures and `e2e-cms`/`e2e-folders` still use Stellantis brand names, not run | `test/` |
| `[TEST] Grecale press materials` (published, flagged technical sheet) is the test document: delete it from the Manager before going live | Press Kit Manager → Grecale |
| Document template: the legacy "Schede tecniche" list was removed and a CSS rule keeps the viewer visible on technical-sheet documents (Webflow condition on `.box-container`); better: remove that condition in the Designer | `site/webflow-code/document-template.html` |
| Media Site link of the models = https://www.media.stellantis.com/em-en/maserati (to confirm) | Events items |

## Statistics (basic, anonymous)

Agreed with the client on 24 Nov 2026: Base level + basic numbers (total visits, downloads, QR code vs direct link).

- The QR code must point to `https://www.maserati-day-2026-modena.com/?src=qr`; every other link without the parameter.
- Site: registered inline script `MaseratiStats` (Webflow → site scripts, footer, source in `site/webflow-code/stats-beacon.js`)
  sends `POST /t {p: path, l: 1 if first page of a visit, q: 1 if ?src=qr}`. No cookie, no storage.
- Worker: counts page views, visits (QR / link), `/f/...?dl` downloads and ZIPs; bots excluded; country from Cloudflare.
  One empty object per event in the R2 bucket `mas26-stats` (`e/<day>/...`, data in the metadata), past days summed in `roll/<day>.json`.
  No IP address and no visitor identifier are stored, so unique visitors cannot be counted.
- Manager: **Statistiche** (`/upload/stats/`): totals, QR vs link, day by day, top files / documents / pages, countries, CSV export.
  API: `GET /api/admin/stats?from=YYYY-MM-DD&to=YYYY-MM-DD` (Bearer token).
- Before going live: empty the test data (`npx wrangler r2 object delete` on `mas26-stats`, or delete the bucket content from the dashboard)
  and add a line about anonymous access statistics to the privacy / cookie texts if legal asks for it.

## API

| Route | |
| --- | --- |
| `GET /api/list?folder=brand/folder` | public file list (JSON) |
| `GET /api/sheets` | slugs of the documents flagged "Technical sheet" |
| `GET /f/<key>` · `?dl` | file (range requests), `?dl` forces download |
| `GET /zip/<brand>/<folder>` · `?sub=` | streaming ZIP of the document (paths kept) or of one sub-folder |
| `POST /api/login` | `{password}` → session token (12 h) |
| `GET /api/admin/state` | brands, categories, documents (Webflow) + folder stats |
| `POST /api/admin/docs` | create a document (draft) |
| `PATCH/DELETE /api/admin/docs/:id` | edit (republished if live) / delete with its files |
| `POST /api/admin/docs/:id/publish` · `unpublish` · `folder` | publishing, media folder for older items |
| `/api/admin/cms/<key>[/<id>[/publish\|unpublish]]` | other collections (brands, press contacts) |
| `POST /api/admin/image?name=` | image for a CMS image field (body = file, max 8 MB) → `{ url }` |
| `DELETE /api/admin/folder` | delete a sub-folder, or a folder no document uses |
| `/api/admin/*` | upload, multipart, rename, delete file, folders (Bearer token) |

## Deploy

```bash
npm install
npx wrangler login                       # or CLOUDFLARE_API_TOKEN + CLOUDFLARE_ACCOUNT_ID
npx wrangler r2 bucket create mas26-media
npx wrangler secret put UPLOAD_PASSWORD  # password for /upload
npx wrangler secret put TOKEN_SECRET     # any long random string
npx wrangler secret put WEBFLOW_TOKEN    # Webflow site API token: CMS read/write
npx wrangler deploy
```

Then set `STL_MEDIA_HOST` in the head code of the Webflow page
**All Documents Template** to the deployed URL (e.g.
`https://mas26-media.<account>.workers.dev` or a custom domain) and publish.

Collection IDs and the site URL are `vars` in `wrangler.jsonc`.

## Reliability

- Webflow calls are retried on rate limits (429) and outages (5xx, network).
- In the page every request has a timeout and is retried on network errors;
  every retried operation is safe to repeat (rename and delete are idempotent),
  creating a document is never sent twice.
- If Webflow is down the manager says so and still lets you manage files.
- The Webflow field slugs used are in `src/webflow.js` (`F`).

## Local development

```bash
printf 'UPLOAD_PASSWORD="test"\nTOKEN_SECRET="dev"\nWEBFLOW_TOKEN="test-token"\nWEBFLOW_API="http://localhost:9911/v2"\n' > .dev.vars
node test/mock-webflow.mjs 9911 flaky &   # fake Webflow CMS API, 25% of calls answer 429
npx wrangler dev          # local R2, http://localhost:8787/upload/ (password: test)
node test/zip.test.mjs && node test/zip64.test.mjs /tmp/t64.zip
# browser end-to-end (needs `npm i --no-save playwright`), see the header of the file
BASE=http://localhost:8787 PW=test FILES=/path/to/fixtures node test/e2e.mjs
BASE=http://localhost:8787 PW=test FIXTURES=/path/to/fixtures node test/e2e-folders.mjs
BASE=http://localhost:8787 PW=test node test/e2e-cms.mjs
```

## Brand pages and the "Brand" field

Documents carry a plain-text **Brand** field (brand slug) filled by the manager
(new documents, and any missing value every time the manager opens). The
documents list of the Events template is filtered by `Brand = current Event's
Slug`, so each brand page can list up to 100 documents of its own brand.
