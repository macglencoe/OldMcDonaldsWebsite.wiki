# Feature Flags System

## Purpose
This feature flag rebuild replaces the bundled json flags with a solution backed by Blob Storage and React context. It keeps server and client components in lockstep, gives us full control over rollout cadence, and keeps legacy helpers working without sweeping refactors.

## High-Level Architecture

    Request hits Next.js route
        +-- app/layout.js (server component)
            +-- await loadFlags()
            +-- memoises getFeatureEvaluator(flags)
            +-- wraps children in <FlagsProvider flags={flags}>

    React tree
        +-- Server components call getFeatureEvaluator() on demand
        +-- Client components call useFlags()
            +-- provides { flags, isFeatureEnabled, getFeatureArg }

    Shared caches
        +-- public/lib/featureEvaluator.js (boolean gates)
        +-- public/lib/featureArguments.js (argument lookups)
        +-- both stay synchronised via setFeatureFlags / setFeatureArgumentFlags

    Observability
        +-- app/flags.js funnels diagnostics to @vercel/analytics/server

One fetch per request is the goal. The root layout is the natural place to do it because every page flows through that component.

## Blob Payloads
Flags live wherever `process.env.FLAGS_URL` points. The loader expects a top-level object keyed by flag name. Each value can carry `default`, `operator`, `conditions`, and optional `args`.

```json
{
  "show_flood_banner": {
    "default": false,
    "operator": "AND",
    "conditions": [
      { "criteria": "env", "operator": "in", "value": ["production", "preview"] },
      { "criteria": "time", "operator": "before", "value": "2025-11-02T00:00:00.000Z" }
    ],
    "args": [
      {
        "key": "dates",
        "type": "dates",
        "values": ["2025-10-12T17:00:00.000Z"]
      }
    ]
  }
}
```

`public/flags/featureFlags.json` is shipped in the repo as a seed file. Point `FLAGS_URL` at that asset during local development or copy its contents into the blob service that production hits.

## Server Loader (`app/flags.js`)
The loader is responsible for fetching, validating, caching, and instrumenting the flag payload.

- **`loadFlags()`** - Issues a `fetch` against `FLAGS_URL` with `next: { revalidate: 30 }`, so Next.js will reuse the response for 30 seconds. Successful responses hydrate the in-memory `lastKnownGood` cache and update both evaluator modules.
- **`getFlags()`** - Returns `lastKnownGood` for debugging, tests, or console inspection.
- **`getFeatureEvaluator(flags?)` / `getFeatureArgumentGetter(flags?)`** - Each helper returns a closure bound to whichever payload you pass. When omitted they default to `lastKnownGood`, keeping server components lightweight.

Error handling leans defensive:

1. Missing environment variable → log an error, clear caches, emit `flags_env_missing` and `flags_cache_cleared`.
2. Non-200 responses → log details, emit `flags_fetch_failure`, and when it is a 404 also emit `flags_blob_not_found` with the missing path. In these transient cases we retain the existing `lastKnownGood` payload so callers keep seeing the last successful configuration.
3. Parse issues or non-object JSON → treated as invalid payloads; caches reset and diagnostics are recorded because the payload itself is corrupt.
4. Network failures → caught and routed through the same handler, but they now fall back to `lastKnownGood` rather than blowing away the cache.

All analytics calls run through `safeTrack()` to avoid throwing if the analytics backend hiccups.

## React Context (`app/FlagsContext.js`)
`FlagsProvider` takes the payload returned by the loader (or `{}` when unavailable) and prepares a context value with three pieces of state:

- `flags` - the raw object for components that want direct inspection.
- `isFeatureEnabled` - a memoised closure returned by `createFeatureEvaluator(flags)`.
- `getFeatureArg` - a memoised closure from `createFeatureArgumentGetter(flags)`.

The provider also calls `setFeatureFlags` and `setFeatureArgumentFlags` to keep the legacy helpers in `public/lib` up to date on the client. `useFlags()` throws when no provider is present, which helps catch configuration regressions early. Any client component rendered by the app shell already sits under the provider because `app/layout.js` wraps the entire tree.

## Evaluator Modules (`public/lib`)
Both modules follow the same pattern: a module-level cache plus helpers to swap that cache or read from it.

### `featureEvaluator.js`
- `setFeatureFlags(flags)` - replaces the cache with a validated object (defaults to `{}` when `flags` is falsy).
- `isFeatureEnabled(key, context?)` - returns the evaluated boolean, falling back to the flag’s `default` when the flag or operator is unknown.
- `createFeatureEvaluator(flags)` - returns a closure bound to a specific payload so server components can evaluate without mutating shared state.
- **Condition support**:
  - `time` with `before` / `after` operators. Uses `context.now` when provided, otherwise current time.
  - `env` with `equals` or `in`. Pass `context.env` to override the default environment.
  - Unknown criteria and operators log a warning and return `false` or `default` respectively.

### `featureArguments.js`
- `setFeatureArgumentFlags(flags)` - mirrors the evaluator cache for argument lookups.
- `getFeatureArg(key, param)` - reads from the active cache; returns the argument object or `null`.
- `createFeatureArgumentGetter(flags)` - returns an argument lookup bound to a particular payload.

Because both modules rely entirely on the cache setters, no one imports JSON directly anymore. Whatever the loader fetched is what the runtime sees.

## Using Flags
The workflow divides cleanly between server components, client components, and legacy modules.

### Server Components
Fetch once and reuse the helpers:

```js
// app/layout.js
export default async function RootLayout({ children }) {
  const flags = await loadFlags();
  const isFeatureEnabled = getFeatureEvaluator(flags);

  return (
    <html lang="en">
      <body>
        {isFeatureEnabled('show_cookie_notice') && <CookieNotice />}
        <FlagsProvider flags={flags}>{children}</FlagsProvider>
      </body>
    </html>
  );
}
```

Other server components can either accept `isFeatureEnabled` as a prop from the layout or call `getFeatureEvaluator()` with no arguments to reuse the shared cache.

### Client Components
Consume the context hook for ergonomic access:

```js
'use client';
import { useFlags } from '@/app/FlagsContext';

export default function Footer() {
  const { isFeatureEnabled, getFeatureArg } = useFlags();
  const floodDates = getFeatureArg('show_flood_banner', 'dates')?.values ?? [];

  if (!isFeatureEnabled('show_vendor_promos')) return null;

  // render footer content...
}
```

`useFlags()` always returns stable function references thanks to `useMemo()`, so components can safely list them in dependency arrays.

### Legacy Modules
Imports such as `import { isFeatureEnabled } from '@/public/lib/featureEvaluator'` still work. Whenever the loader or provider runs, both caches refresh, so shared modules continue to see the latest data without refactoring call sites yet.

## Analytics and Observability
Every meaningful branch in `app/flags.js` reports an event via `@vercel/analytics/server`:

- `flags_fetch_success` with `{ source: 'remote' }` whenever a payload lands.
- `flags_fetch_failure` tagged with `{ reason, status }` to bucket network, HTTP, and parsing issues.
- `flags_blob_not_found` when the blob returns 404 (includes the missing `path` and `runtime: 'server'`).
- `flags_env_missing` when `FLAGS_URL` is absent.
- `flags_cache_cleared` whenever caches reset, paired with `{ trigger, runtime }`.

These events give visibility into rollout health. If flags look stale in production, start by inspecting these analytics streams.
