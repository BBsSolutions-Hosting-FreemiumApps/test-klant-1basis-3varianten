# Changelog — Basis 0

Alle structurele, visuele en tekstuele wijzigingen worden eerst in `basis-0/` doorgevoerd en hier vastgelegd voordat varianten worden bijgewerkt.

## [2026-11-28] - Initiële setup
### Toegevoegd
- Template-repository `agency-starter-4layers` aangemaakt als private template onder `BBsSolutions-Hosting-FreemiumApps`.
- `AGENTS.md` en `STATUS.md` toegevoegd met `Variant B` (WordPress + CrocoBuilder) als actieve `LIVE`-stand.

### Sync-status naar varianten
- [ ] Variant A (Edge / Astro)
- [ ] Variant B (WordPress)
- [ ] Variant C (Next.js / App)

## [2027-XX-XX] - Starter-bestanden voor varianten
### Toegevoegd
- `variant-a-edge/README.md` met uitleg over de Edge/Astro/HTML5-variant en koppeling met `basis-0/tokens/tokens.css` en `basis-0/content/pages.json`.
- `variant-b-wordpress/README.md` met uitleg over de WordPress + CrocoBuilder-variant (LIVE) en werkafspraak voor synchronisatie via staging.
- `variant-c-app/README.md` met uitleg over de Next.js/App-variant en overdracht van tokens/content uit `basis-0/`.

## [2026-11-28] - Test-klantgegevens Studio Noordtest in Basis 0
### Gewijzigd
- `basis-0/content/pages.json`: merknaam (`Studio Noordtest`), domein (`https://www.studionoordtest.nl`), paginatitels en hero/highlight-teksten gevuld met de test-klantgegevens (kernaanbod: praktische maatwerkwebsites, snelle landingspagina's, heldere digitale oplossingen; primaire CTA "Plan een kennismaking" → `/contact`, secundaire CTA "Bekijk diensten" → `/diensten`). JSON-schema en sectietypes (`hero`, `highlights`, `page-header`, `contact-block`) zijn ongewijzigd.
- `basis-0/tokens/tokens.css` en `basis-0/tokens/tokens.json`: herkenbaar test-kleurenpalet voor Studio Noordtest — diepe teal primary (`#0f766e`) met wit contrast (`#ffffff`), teal-tinted surface (`#f0fdfa`) en border (`#cfe6e2`). Alle tokennamen en structuur zijn gelijk gebleven.
- `basis-0/figma/README.md`: klant/project ingevuld met Studio Noordtest en placeholder-link voor het Figma-bestand.

### Waarom
- Test van de volledige workflow waarbij de klant zelf gegevens aanlevert; Basis 0 is de bron van waarheid vóór een gerichte sync naar een variant.

### Sync-status naar varianten
- [x] Variant A (Edge / Astro) — gesynced naar Studio Noordtest (zie entry hieronder)
- [ ] Variant B (WordPress)
- [ ] Variant C (Next.js / App)

## [2026-11-28] - Sync Basis 0 → Variant A (Edge) — Studio Noordtest
### Aangepast (alleen in variant-a-edge/)
- `variant-a-edge/index.html` (nieuw): test-/previewpagina die live koppelt naar de bron — tokens via `../basis-0/tokens/tokens.css`, content via `fetch('../basis-0/content/pages.json')`. Toont merknaam/domein, navigatie, CTA's ("Plan een kennismaking" → `/contact`, "Bekijk diensten" → `/diensten`), hero, highlights, page-header en contact-block van Studio Noordtest in het teal testpalette (primary `#0f766e`). Alle stijlen via token-variabelen; geen hardcoded kleuren.
- `variant-a-edge/README.md`: sectie "Sync Studio Noordtest (2026-11-28) — TEST-preview" toegevoegd met koppeling, status (`STANDBY`/`TEST`) en testinstructie.

### Governance-check
- `basis-0/` is **ongewijzigd** (geen writes; geverifieerd via git status).
- `variant-b-wordpress/` en `variant-c-app/` zijn **niet aangeraakt**.
- 1-Live-regel intact: `STATUS.md` ongewijzigd — **Variant B (WordPress) is LIVE**, Variant A is `STANDBY`/`TEST` (preview), Variant C `STANDBY`.
- Koppeling geverifieerd: via een lokale statische server zijn `/variant-a-edge/../basis-0/tokens/tokens.css` (HTTP 200, `--color-primary: #0f766e`) en `/variant-a-edge/../basis-0/content/pages.json` (HTTP 200, `brandName: Studio Noordtest`) correct bereikbaar.

### Sync-status naar varianten
- [x] Variant A (Edge / Astro)
- [ ] Variant B (WordPress)
- [ ] Variant C (Next.js / App)

## [2026-11-28] - STATUS.md bijgewerkt voor testronde Studio Noordtest
### Gewijzigd
- `STATUS.md`: titel hersteld naar `# Project Status — Studio Noordtest`; live domein bijgewerkt naar `https://www.studionoordtest.nl`; staging-URLs naar `a-studionoordtest.pages.dev` / `app-studionoordtest.vercel.app`; sync-kolom toegevoegd. **1-Live-regel behouden:** Variant B (WordPress) blijft de enige `LIVE`-variant; Variant A (`STANDBY`/`TEST`, gesynct met `basis-0/` in commit `93c8cb4`) en Variant C (`STANDBY`, niet gesynct) nadrukkelijk als zodanig gemarkeerd. Duidelijk vermeld dat Variant B (LIVE) nog niet is gesynct met de nieuwste Studio Noordtest-bron.

### Governance-check
- `basis-0/`, `variant-a-edge/`, `variant-b-wordpress/` en `variant-c-app/` zijn **niet aangeraakt**; alleen `STATUS.md` en `CHANGELOG.md` gewijzigd.

### Sync-status naar varianten
- [x] Variant A (Edge / Astro) — commit `93c8cb4`
- [ ] Variant B (WordPress) — LIVE, nog niet gesynct met nieuwste bron
- [ ] Variant C (Next.js / App)
