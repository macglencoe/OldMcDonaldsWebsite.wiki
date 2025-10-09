The `feature/` namespace isolates scoped work to individual branches, allowing asynchronous development and modular tracking. Each feature is documented below, with the goal of making the repository more maintainable and transparent.

> **Note:** This document may not always be up-to-date. Please update your feature branch entry as changes are made.

# Feature Flags | `feature/flags`
This branch maintains the custom feature flags system.

- **Purpose**: This branch creates a central, easy way to gate features around the site with conditions
- **Key Components**: 
  - `public/flags/featureFlags.json`: Where all feature flags and conditons are defined
  - `public/lib/featureEvaluator.js`: Utility for evaluating features based on defined conditions
  - `public/lib/featureArguments.js`: Utility for retrieving feature arguments
- **Integration**:

  Import `isFeatureEnabled()` from the feature evaluator, then call it inline to evaluate a given feature's conditions based on provided context:
  ```jsx
  import { isFeatureEnabled } from "@/public/lib/featureEvaluator";

  // ... //
  
  { isFeatureEnabled("show_night_maze_ad", {
      now: new Date()
  }) && (
      <NightMazeBanner />
  )
  ```
- **Merge Target**: -> `staging`, `main`
