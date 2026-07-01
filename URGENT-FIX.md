# URGENT: Koops geolocation / UK market fix

## What broke

This morning's performance work did not remove Orbe, but it likely made the geolocation bug worse:

1. **Orbe API is rate-limited right now** — the live store returns:
   `You have exceeded the limit of requests for the current period`
   When that happens, Orbe falls back to Shopify geolocation and can behave unpredictably.

2. **Orbe auto-resets manual UK selection** — when a shopper picks **United Kingdom** but their IP is still in Europe, Orbe detects a mismatch and can auto-submit the popup again with **Europe + Spanish** (`/es-eu`).

3. **UK market is English-only** — `/en-gb` has no Spanish locale. Europe uses `/es-eu`.

## Fix in 10 minutes (do these in order)

### Step 1 — Roll back this morning's risky perf toggles (Shopify admin)

**Online Store → Themes → Customize → Theme settings** (or check **Apps** embeds):

| Check | Action |
|-------|--------|
| **Orbe → Settings → Geolocation → "When a customer comes back"** | Set to **"Always redirect based on country preference"** (so UK choice sticks) OR temporarily disable auto-redirect |
| **Orbe → Settings → Geolocation → Language settings** | Turn **OFF** "Automatically redirect if they're in the right store but browsing in a different language" |
| **Orbe → Settings → Geolocation → Defer until scroll** | Must be **OFF** (`mdApp_deferUntilScroll` should stay `false`) |
| **Judge.me → Speed / advanced loading** | If enabled this morning, set **Advanced speed features** back to default / off |
| **Theme `header.liquid` lazy Splide block** | The `ensureSplide()` block is fine for performance; it does not need removal for this fix |

### Step 2 — Deploy the emergency theme patch (5 min)

1. **Online Store → Themes → Edit code**
2. Open `layout/theme.liquid`
3. In `<head>`, paste the contents of:
   `shopify-fixes/orbe-geolocation-emergency-fix.liquid`
   **before** the Orbe app embed / before `</head>`
4. **Save**

This patch:
- Sets Orbe cookies to `GB` + `en` on `/en-gb`
- Suppresses the popup from re-firing immediately
- Forces the Orbe form to keep UK if it tries to auto-submit

### Step 3 — Fix Orbe API quota (contact Orbe or upgrade)

The store is on **Orbe free plan** (`mdApp_currentPlan = 'free'`). Heavy testing after perf changes can exhaust the geolocation API.

- **Orbe app → Support**: ask to reset API quota or upgrade plan
- Until quota resets, geolocation will use Shopify fallback and may feel "broken"

### Step 4 — Verify (2 min)

1. Open a **private/incognito** window
2. Go to `https://koopsbrand.com/es-eu`
3. Open the country popup → select **United Kingdom** → **Shop now**
4. Confirm URL stays `https://koopsbrand.com/en-gb` (English, GBP)
5. Refresh the page — it should **not** jump back to `/es-eu`

Clear these if testing repeatedly:
- Cookies: `mdApp_countryCodeDomain`, `mdApp_showRecommendationLang`, `mdApp_cookieModalTime`, `localization`
- Session storage: `orbeSession`, `orbeShopNow`

## Root cause (for your dev team)

- Geolocation app: **Orbe** (`orbe.min.js`, v5.4.1a)
- UK mapping: `GB` → `/en-gb`, English only
- EU mapping: `AT`, `FR`, `IE`, etc. → `/es-eu` or `/en-eu`
- Bug path: `processGeolocation()` when `localCountry !== remoteCountryCode` re-selects geo country and may auto-click submit when cookie country ≠ geo country

## If you have GitHub-connected theme

Cherry-pick or copy only `shopify-fixes/orbe-geolocation-emergency-fix.liquid` into `theme.liquid` on your live branch. Do **not** wait for a full theme redeploy if the store is down — apply Step 2 directly in the Shopify code editor first.
