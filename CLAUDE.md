# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

"Квіткова комора": a static, client-only flower-seed catalog (React + TypeScript + Vite). There is no backend, no accounts and no database. The UI, error messages, README and code comments are in Ukrainian; keep new user-facing text in Ukrainian.

## Commands

- `npm run dev`: Vite dev server. The app is served under `/seed-catalog/` (see `base` in `vite.config.ts`), not at `/`.
- `npm run build`: `tsc -b && vite build`. This is the only type check; there is no linter and no test suite.
- `npm run preview`: serve the built `dist/`.

Deployment: every push to `main` builds and deploys to GitHub Pages (`.github/workflows/deploy.yml`, Node 22, `npm ci`).

## Architecture

- **Startup (`src/main.tsx`)**: fetches `${BASE_URL}app-config.json` (from `public/`), validates it with `parseAppConfig` (`src/types/appConfig.ts`), injects the Google Fonts stylesheet, and only then renders `<App config={config} />`. If the config is invalid, the app shows an error instead of rendering. A new config field must be added to both the `AppConfig` type and `parseAppConfig`. The config is public and must not hold secrets.
- **`src/App.tsx`** holds almost all state and logic: the catalog, filters and search, the add/edit form, the theme, the cart and the catalog mode. The components in `src/components/` are dialogs and views that receive props from it.
- **Two catalog modes**:
  - `local`: the catalog lives in `localStorage` and can be edited.
  - `online`: a read-only catalog loaded from the published Google Sheet CSV at `config.onlineCatalogCsvUrl`. Editing and import are turned off.

  The default mode is online. Switching from online to local overwrites the local catalog with the current online snapshot.
- **localStorage keys**:
  - `flower-seeds-v1`: the catalog.
  - `flower-seeds-cart-v1`: the cart.
  - `flower-seeds-mode`: the catalog mode.
  - `flower-seeds-theme`: the theme.
  - `flower-seeds-show-sowing-periods` and `flower-seeds-show-flowering-period`: display toggles.

  Whenever the seed list changes, the cart is passed through `reconcileCart` against it.
- **Data model (`src/types/seed.ts`)**: the `Seed` type plus helpers that normalize legacy or optional fields. Two examples:
  - `getSeedGrowingDifficulty` treats a missing value as `easy`.
  - `getSeedImageEntries` reads both old single-image records and the newer image-entry format.

  Read seed fields through these helpers rather than directly.
- **CSV/JSON (`src/components/ImportExportMenu.tsx`)**:
  - `csvFields` sets the CSV column order.
  - Array and object fields (`tags`, `secondaryTags`, `commonNames`, `commonNamesEng`, `colors`, `images`, `priceOptions`, `sowingPeriods`) are stored as JSON strings inside CSV cells.
  - Boolean fields must be `true` or `false`.
  - `parseSeedsCsv` parses the CSV with PapaParse and `normalizeSeed`. It is used both by file import and by the online Google Sheet loader.

  Adding a `Seed` field usually means updating the type, `csvFields`, the parsing and normalization in this file, the form in `App.tsx`, and `SeedDetails.tsx`.
- **Pricing**: every seed must have `priceOptions`, a list of packaging options, each with a price and a stock quantity. The old single `price`/`quantity`/`unit` format is rejected.
- **Styling**: everything is in one file, `src/style.css`. It also defines the five color themes.

## Local-only tooling

`scripts/` is gitignored. It holds personal photo tooling with its own `package.json`: WebP conversion (`convert_photo.sh`, `batch_convert.sh`) and uploads to Contentful (`upload.js`, `batch_upload.sh`), which read credentials from a `.env` file. It is not part of the app build.
