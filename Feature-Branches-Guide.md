The `feature/` namespace isolates scoped work to individual branches, allowing asynchronous development and modular tracking. Each feature is documented below, with the goal of making the repository more maintainable and transparent.

> **Note:** This document may not always be up-to-date. Please update your feature branch entry as changes are made.

# Feature Flags | `feature/flags`
This branch maintains the custom feature flags system.

- **Purpose**: A central, easy way to gate features around the site with conditions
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

# Error Pages | `feature/error-pages`

This branch maintains the error pages' content and functionality

- **Purpose:** Error pages such as `404` or `500` that are branded and conditionally provide error information
- **Key Components:**
  - `components/error/errorPage.js`: Reusable component for error pages for cohesive branding
  - `app/error.js`: `500` error page
  - `app/global-error.js`: Catch-all error page
  - `app/not-found.js`: `404` error page
- **Integration:** No integration necessary
- **Merge Target**: -> `staging, `main`

# Content | `feature/content`

This branch maintains all copy and visual content in the website

- **Purpose:** Text, images, and other parts of the website that are non-technical.
- **Key Components:** None
- **Integration:** No integration necessary
- **Merge Target:** -> `staging`, `main`



# Photo Ops Contest | `feature/photo-ops-contest`

- **Purpose:**
- **Key Components:**
  
- **Integration:**
- **Merge Target:**