# Project Status — Studio Noordtest

- **Live domein:** `https://www.studionoordtest.nl`
- **Actieve LIVE-variant:** `Variant B` (WordPress + CrocoBuilder) — de enige LIVE-variant (1-Live-regel: maximaal 1 variant live)
- **Laatste sync met Basis 0:** 2026-11-28 — Variant A gesynct in commit `93c8cb4`; **Variant B (LIVE) is nog niet gesynct** met de nieuwste Studio Noordtest-bron in `basis-0/`

| Laag | Stack | Status | Sync met Basis 0 | URL / Locatie |
| :--- | :--- | :--- | :--- | :--- |
| **Basis 0** | Figma + Tokens + Content | `BRON` | — (bron van waarheid) | `/basis-0/` (intern) |
| **Variant A** | Astro / HTML5 | `STANDBY` / `TEST` | ✅ gesynct (commit `93c8cb4`, 2026-11-28) | `https://a-studionoordtest.pages.dev` |
| **Variant B** | WordPress + CrocoBuilder | `LIVE` | ⚠️ nog niet gesynct met nieuwste Studio Noordtest-bron | `https://www.studionoordtest.nl` |
| **Variant C** | Next.js / Sanity | `STANDBY` | niet gesynct | `https://app-studionoordtest.vercel.app` |

## Kort wissel-overzicht (maximaal 1 variant LIVE)
1. Controleer of de doelvariant synchroon loopt met `basis-0/` en `CHANGELOG.md`.
2. Test op staging/preview en zet de DNS/Cloudflare-route om.
3. Zet de vorige live-variant direct op `STANDBY` en update `STATUS.md`.
