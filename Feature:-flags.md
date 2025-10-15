# Feature Flags with Statsig & Vercel Flags SDK

This document explains how the Old McDonald’s site manages feature flags after the migration from bundled flags with custom evaluators to Statsig. It covers the server-side loading flow, client-side access patterns, dynamic config/argument support, and operational guidelines for adding or modifying flags.

---

## Overview

The app now relies on **Statsig** as the source of truth for all feature gates and dynamic configuration. On the Next.js side we use Vercel’s **Flags SDK (`flags/next`)** to:

- define a catalog of gates and dynamic configs (`app/flags.js`)
- identify the visitor so Statsig can evaluate personalized rules
- evaluate all relevant flags during a server render
- expose normalized data to both server and client components through React context (`app/FlagsContext.js`)

Dynamic configs (currently used for `show_flood_banner`) let us bundle argument payloads alongside the gate toggles.

---

## File map

| File | Purpose |
| --- | --- |
| `app/flags.js` | Central Statsig integration: flag definitions, evaluation helpers, argument normalization. |
| `app/FlagsContext.js` | React context that surfaces `isFeatureEnabled` and `getFeatureArg` to client components. |
| `app/layout.js`, `app/page.js`, `app/activities/...`, etc. | Server components that call `loadFlags()` and pass the result to `<FlagsProvider>`. |
| `components/home/floodBanner.js`, `components/contactForm.js`, `components/footer.js`, etc. | Client components that call `useFlags()` to read gates/args. |
| `docs/feature-flags.md` | This reference document. |

Legacy files removed: `public/lib/featureEvaluator.js`, `public/lib/featureArguments.js`, `public/flags/featureFlags.json`. All flag logic is now runtime-evaluated.

---

## Server-side evaluation flow

`app/flags.js` exports three primitives:

- `loadFlags(options?)`: Resolves `{ gates, configs }` by calling Statsig via `flags/next`. Results are memoized per request to avoid duplicate SDK calls.
- `getFeatureEvaluator(flags?)`: Returns a function `isEnabled(key)` that reads a pre-resolved gate snapshot (defaults to the static fallback map) and converts the result to boolean.
- `getFeatureArgumentGetter(flags?)`: Returns a getter `getArg(key, param)` for dynamic config arguments.

```ts
// app/layout.js
const flags = await loadFlags();
const isFeatureEnabled = getFeatureEvaluator(flags);

return (
  <html>
    <body>
      {isFeatureEnabled('show_cookie_notice') && <CookieNotice />}
      <FlagsProvider flags={flags}>{children}</FlagsProvider>
    </body>
  </html>
);
```

> **Note**: All server components that need gates must call `loadFlags()` themselves (or reuse the `flags` object provided by a parent). The helpers accept an optional snapshot argument so you can reuse work instead of re-evaluating Statsig.

### Request identification

Statsig requires a user object for targeting and to produce deterministic stable IDs. The file `app/flags.js` registers a custom `identify` implementation:

- first tries the `statsig-stable-id` cookie (Statsig’s client SDK writes this)
- falls back to `x-vercel-id`, then `x-request-id`, then IP address, finally `"anonymous"`
- sets `userAgent` and `custom.vercelId` properties when available

This identity function feeds both gate and config evaluations, so Statsig rules can target environment, user segments, etc.

### Gate definitions

The array `GATE_DEFINITIONS` lists every feature toggle, its canonical key, and its default value (used if Statsig is unavailable). Each entry becomes a `flags/next` feature declaration behind the scenes. The adapter automatically logs exposures so Statsig analytics stay accurate.

### Dynamic config definitions

`CONFIG_DEFINITIONS` drives argument fetching. For each entry we specify:

- `statsigKey`: the actual Statsig Dynamic Config ID (e.g. `show_flood_banner_config`)
- `flagKey`: the key we register with `flags/next` (defaults to `${statsigKey}.config`)
- `targetKey`: the name consumers use in `getFeatureArg` (defaults to the Statsig key without suffix)
- `defaultValue`: fallback structure if Statsig returns nothing

When `loadFlags()` runs, it evaluates every config, normalizes its shape, and stores entries in `configs[targetKey]`.

---

## Client-side access with `FlagsProvider`

`app/FlagsContext.js` exports:

- `FlagsProvider`: wraps parts of the tree that need flags. It expects the `{ gates, configs }` snapshot produced on the server, but defaults to empty maps if none is supplied.
- `useFlags()`: returns `{ flags, isFeatureEnabled, getFeatureArg }`.

Example usage inside a client component:

```tsx
// components/home/floodBanner.js
const { getFeatureArg } = useFlags();
const datesArg = getFeatureArg('show_flood_banner', 'dates');
const dates = Array.isArray(datesArg?.values) ? datesArg.values : [];
```

The provider memoizes the derived helpers so consumers aren’t re-created on every render. Arguments are given a consistent structure: each response has `{ key, values: string[], raw }`, where `raw` is whatever Statsig returned for that key.

### Server components that also need flags

Server-only code (e.g. `app/page.js`, `components/home/hero.js`) should call `loadFlags()` and `getFeatureEvaluator()` directly at the top of the module. They don’t need the context because they execute on the server side only. You can still pass the same `flags` object down to `<FlagsProvider>` so client components reuse the data without re-fetching.

---

## Working with arguments / dynamic configs

Statsig namespaces feature gates and dynamic configs separately but they share the same key space as a whole. Because we already have a gate named `show_flood_banner`, the dynamic config uses `show_flood_banner_config` to avoid collisions. The Next.js adapter maps that back to `show_flood_banner` via `targetKey`.

In the Statsig Console:

1. Create or edit the Dynamic Config `show_flood_banner_config`.
2. Provide payload data in one of two supported shapes:

   ```jsonc
   // Structured form (mirrors the old Edge Config schema)
   {
     "args": [
       {
         "key": "dates",
         "type": "dates",
         "values": ["2025-10-12T17:00"]
       }
     ]
   }
   ```

   ```jsonc
   // Simplified form (per-key values)
   {
     "dates": ["2025-10-12T17:00"]
   }
   ```

Both variants normalize to the same `getFeatureArg('show_flood_banner', 'dates')` response.

### Adding a new argument-based flag

1. Set up the gate in Statsig (Feature Gate for on/off behavior).
2. Create a Dynamic Config for its payload (choose a unique key).
3. Update `CONFIG_DEFINITIONS` with `{ statsigKey, targetKey, defaultValue }`.
4. Read the argument with `getFeatureArg(targetKey, param)` in your component.

If the config functions as a simple toggle with only top-level properties, you can omit the old `args` array entirely, since the normalization logic handles both patterns.

---

## Fallback behavior & error handling

- All gates have a `defaultValue`. If Statsig errors or the SDK can’t initialize, `loadFlags()` logs the issue and returns the default map.
- Dynamic configs default to an empty object. `getFeatureArg` returns `null` when the argument is absent.
- When `options.force` is passed to `loadFlags({ force: true })`, the function bypasses the per-request memoization. This is useful for manual refreshes (e.g., admin routes) but should be avoided during normal renders for performance.
