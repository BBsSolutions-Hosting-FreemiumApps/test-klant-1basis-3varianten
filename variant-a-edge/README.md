# Variant A: Edge / Astro / HTML5

**Status:** `STANDBY` / `TEST` — volgens `STATUS.md` is momenteel **Variant B (WordPress) LIVE**; Variant A draait alleen op staging/preview (maximaal 1 variant live).

## Overzicht
Deze variant gebruikte **Astro** of pure **HTML5/CSS/JS** voor een statische, light-weight opzet. De opmaak en structuur zijn gebaseerd op de centrale bron in `basis-0/`.

## Gebruikte bronnen uit Basis 0
- **Tokens:** `basis-0/tokens/tokens.css` (CSS custom properties voor kleuren, fonts, spacing, etc.)
- **Content:** `basis-0/content/pages.json` (structuur en teksten voor alle pagina's)
## Sync Studio Noordtest (2026-11-28) — TEST-preview
- `index.html` in deze map is een test-/previewbestand dat **live koppelt** naar de bron: styles via `<link href="../basis-0/tokens/tokens.css">` en content via `fetch('../basis-0/content/pages.json')`. Er is geen kopie van tokens/content in deze variant en `basis-0/` is hierbij **ongewijzigd** gelaten.
- De preview toont merknaam/domein, navigatie, CTA's, hero, highlights, page-header en contact-block van **Studio Noordtest** (`https://www.studionoordtest.nl`) in het teal testpalette (primary `#0f766e`). Alle stijlen gebruiken alleen token-variabelen; er zijn geen hardcoded kleurwaarden.
- Testlokaal: serveer de repo-root (bijv. `npx serve .` of `python -m http.server`) en open `/variant-a-edge/index.html`. Controleer desktop/mobiel, links en console-fouten.

## Werkwijze
1. **Synchronisatie:** Haal altijd de nieuwste versie van `tokens.css` en `pages.json` op voordat je wijzigingen doorvoert.
2. **Lokale ontwikkeling:** Draai Astro of een statische server (bijv. `npx astro dev` of `npx serve`).
3. **Testen:** Controleer op desktop/mobiel: layout, links, formulieren en console-fouten.
4. **Deploy:** Na goedkeuring wordt de build gepusht naar `https://a-klantnaam.pages.dev` (Cloudflare Pages).

## Standaardopzet
- **Framework:** Astro (statisch) of pure HTML5/CSS/JS
- **Stijlen:** Gebaseerd op `tokens.css` (geen hardcoded waarden)
- **Content:** Dynamisch gegenereerd uit `pages.json`
- **Hosting:** Cloudflare Pages (Edge)
