# Old McDonald's Pumpkin Patch Wiki

This page is the index for the codebase that serves Old McDonald's Pumpkin Patch & Corn Maze Website.

## Quick Reference
- **Owner:** *Old McDonald's Pumpkin Patch LLC* (Inwood, WV)
- **Primary maintainer:** Liam McDonald [[macglencoe](https://github.com/macglencoe)] (engineering + PM), supported by McDonald family content contributors
- **Production URL:** https://www.oldmcdonaldspumpkinpatchwv.com

## Platform Overview
- **Runtime:** Next.js 15 with React Server Components; pages live under `app/`
- **Dynamic experiences:** Feature-gated banners, pricing modules, search helpers, and Facebook feed integrations toggled via the in-repo feature evaluator (`public/lib/featureEvaluator`) and CMS interface (branch `cms`).
- **Observability:** Vercel Analytics

## Repository Walkthrough
- `app/` - Route handlers, layouts, metadata, and page-level components (marketing, contests, operations).
- `components/` - Shared UI: navigation, hero modules, promos, forms, feature-flag controlled banners, and data viz widgets.
- `public/` - Static assets (hero photography, social cards, icons, vendor imagery) consumed by Next.js image pipeline.
- `utils/` and `config/` - Date helpers, search index builders, feature flag evaluation helpers (`public/lib/featureEvaluator` and `public/flags/featureFlags.json`), environment wiring.
- `scripts/` - Build-time automation (e.g., `crawlHtmlIndex.js` runs after `next build`).

## Content & Feature Workflow
- Page updates happen directly in JSX; prefer small, descriptive components when adding new seasonal copy.
- Feature flags guard anything time-sensitive (night maze ads, flood alerts, vendor plugs). Coordinate rollout windows before flipping gates.

## Local Development Checklist
1. Install dependencies: `npm install`.
2. Create `.env.local` with Google Maps embed key, Resend credentials, and any other required secrets.
3. Run `npm run dev` for local development (defaults to `http://localhost:3000`).
4. Execute `npm run build` before shipping larger seasonal drops to surface SSR or lint regressions.
5. Optional: Drizzle migrations live under `drizzle/`; run `npm run db:migrate` when working on hayride operations.

## Branch Guide
### `main`
This is the *public* production branch.
- **Deployment:** Automatically deployed to the following domains:
  - `oldmcdonaldspumpkinpatchwv.com`
  - `oldmcdonaldspumpkinpatch.com`

### `staging`
This is a *public* preview branch for internal review of features before production.

Features a preview dashboard with feature tracking and blog posts, alongside a mirror of the staged features.

- **Workflow:** For feature branches requiring internal review, merge with `staging` before `main`. **NEVER** merge `staging` into `main`.
- **Deployment:** Automatically deployed to the following domain:
  - `preview.oldmcdonaldspumpkinpatchwv.com`
- **Authentication:** This branch is **not** protected. This makes it easier for clients to access preview features without having to remember an email and password. 

### `feature/...`
This namespace isolates scoped work in various branches.

- **Workflow:** Open PRs and merge with either `staging` or `main` depending on the need for internal review.
- **Deployment:** `feature/` branches are not deployed to any domain, but are accessible via Vercel preview links. Generally, it is better to merge with `staging` if review is needed for a feature.

### `cms`
Admin dashboard and controls for various data within the website, such as feature flags and pricing.

- **Deployment:** Automatically deployed to the following domain:
  - `admin.oldmcdonaldspumpkinpatchwv.com`
- **Authentication:** This branch is protected with Basic Authentication middleware.
  - This is only enforced in environments where `ENABLE_PREVIEW_PROTECTION` is set to `"1"`.
  - Username is set in environment variable `PREVIEW_USER`
  - Password is set in environment variable `PREVIEW_PASS`

### `hayride-schedule` ([[Documentation|Branch:-hayride‐schedule]])
This is an internal ops interface used by admission booth operators and drivers to track hayride scheduling.

- **Deployment:** Automatically deployed to the following domain:
  - `hayrides.oldmcdonaldspumpkinpatchwv.com`
- **Authentication:** This branch is protected with Basic Authentication middleware.
  - This is only enforced in environments where `ENABLE_PREVIEW_PROTECTION` is set to `"1"`.
  - Username is set in environment variable `PREVIEW_USER`
  - Password is set in environment variable `PREVIEW_PASS`

### New Branches
When making any changes to be merged with `main`, and a `feature/` branch does not exist for the scope, identify the scope and create a new `feature/` branch.

Branches made in the root namespace should remain individual and never be merged with `main`

