The `feature/` namespace isolates scoped work to individual branches, allowing asynchronous development and modular tracking. Each feature is documented below, with the goal of making the repository more maintainable and transparent.

> **Note:** This document may not always be up-to-date. Update your feature branch entry as changes are made.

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

- **Purpose:** Text, images, and other non-technical generic parts of the website.
- **Key Components:** None
- **Integration:** No integration necessary
- **Merge Target:** -> `staging`, `main`

# Layout | `feature/layout`

This branch maintains the reusable parts of the website's user interface

- **Purpose:** Accessible, appealing UI elements that give the website a cohesive experience
- **Key Components:**
  - `app/layout.js`: Technical chrome used on all pages
  - `components/layout.js`: Visual chrome used on most pages, but optional
  - `components/navbar.js`: Header of the website
  - `components/footer.js`: Footer of the website
- **Integration:**
  `components/layout.js` can be used on any page by importing it and using it as the first element in the page function:
  ```jsx
  import Layout from "@/components/layout";
  
  // ... //
  
  export default function Page() {
      return (
          <Layout>
              // ... //
          </Layout>
      )
  }
  ```
- **Merge Target:** -> `main`, `staging`

# FAQ | `/feature/faq`

This branch maintains the Frequently Asked Questions content and usage.

- **Purpose:** Frequently Asked Questions content, and components that display them
- **Key Components:**
  - `app/faq.js`: Main FAQ page
  - `components/faqSearchList.js`: Searchable FAQ list
  - `components/faqDrop.js`: Styled FAQ drop-down
  - `components/auxiliaryFAQ.js`: Non-searchable FAQ list used in page layout conditionally
  - `public/data/faq.json`: Authoritative list of FAQ items
- **Integration:**

  The Auxiliary FAQ is used in the layout component of most pages, rendered only if FAQ questions are assigned to that page.
  
  To add items to the Auxiliary FAQ of a page, add a `"pages"` array to the item in `public/data/faq.json`:
  
  ```json
  {
    "question": "Can I buy tickets online?",
    "answer": "At this time, admission is paid at the gate. Online sales are not currently on our roadmap.",
    "pages": [
      "/visit"
    ],
  },
  ```
- **Merge Target:** -> `staging`, `main`

# Calendar | `feature/calendar`

This branch maintains the Calendar component and content

- **Purpose:** A flexible, functional Calendar provided by FullCalendar, communicating business hours and events to visitors
- **Key Components:**
  - `components/calendar.js`: Wrapper for FullCalendar, contains configuration and weather integration
  - `public/data/schedule.json`: Event data used in the calendar
- **Integration:**
  `components/calendar.js` `<Calendar>` is consumed by the home page: `app/page.js`
- **Merge Target:** -> `staging`, `main`

# Farm Swap | `feature/farm-swap`

This branch maintains the Farm Swap promotional content

- **Purpose:** Promotes the annual Farm Swap event
- **Key Components:**
  - `components/home/farmSwapBanner.js`: Promotional banner to be displayed on the website home page
- **Integration:** No integration necessary
- **Merge Target:** -> `staging`, `main`

# Maze Game | `feature/main-game`

This branch maintains the Maze Game functionality

- **Purpose:** A QR code scavenger hunt that tracks progress locally
- **Key Components:**
  - `app/maze-game/`: Directory that contains server and client components for progress tracking, as well as dynamic code routes
  - `component/mazeGameEntryForm.js`: Form for submitting user information upon completing the scavenger hunt. Uses Resend API.
  - `public/data/maze-game.json`: Contains current maze game codes and metadata
- **Integration:** No integration necessary
- **Merge Target:** -> `staging`, `main`

# Search | `feature/search`

This branch maintains the search functionality

- **Purpose:** A search bar allowing users to search an index of the entire site
- **Key Components:**
  - `scripts/crawlHtmlIndex.js`: post-build script that outputs an index of each static page
  - `config/keywords.json`: Keywords applied to searches to funnel similar terms
  - `components/home/auxSearch.js`: Search bar used in other parts of the site, linking to `/search`
  - `app/search/`: Directory that contains server and client components for the search page
- **Integration:**
  In `package.json`, add `scripts/crawlHtmlIndex.js` as a `postbuild` script:
  ```json
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "postbuild": "node scripts/crawlHtmlIndex.js"
  },
  ```
- **Merge Target:** -> `staging`, `main`

# Photo Ops Contest | `feature/photo-ops-contest`

- **Purpose:**
- **Key Components:**
  
- **Integration:**
- **Merge Target:**