# Orbit Rush — Official Website & Legal Pages

Static website for **Orbit Rush**, a dual-track 2D space arcade survival game for Android (`com.orbitrush.battleship`) and iOS (`com.orbitrush.arcade`), built with zero external build dependencies and styled to match the in-game UI (`StarfieldBackground`, `SciFiPanel`, and 3D `AnimatedButton` bevels).

---

## Pages & Routes

| Route | File | Description |
| :--- | :--- | :--- |
| `/` | `index.html` | **Home & Showcase** — Interactive auto-play bot demo stage (`1.08 rad/s`), iOS & Android download buttons, **Global Top Rank** button, 10-ship fleet gallery, hazards/rewards/power-ups showcase, interactive planet & space-scene switcher, and 6 game modes overview. |
| `/ranker` | `ranker/index.html` | **Global Top 100 Ranker** — Live Top 100 leaderboard powered by `https://backend-game-g58v.onrender.com/api/leaderboard` with **automatic 60-second refresh**, `#1 In The Galaxy` spotlight, pilot callsign search, and manual refresh. |
| `/privacy` | `privacy/index.html` | **Privacy Policy** — Covers local device storage (`ORBIT_RUSH_SAVE_DATA_V1`), optional Global Leaderboard data, Google AdMob (`requestNonPersonalizedAdsOnly: true`), blocked sensitive permissions, and reset/deletion rights. |
| `/terms` | `terms/index.html` | **Terms of Service** — Covers personal license, leaderboard fair-play rules, virtual currencies/items (no real-money IAP), AdMob rewarded ads, local save responsibility, and disclaimers. |
| `/terms.html` | `terms.html` | Legacy redirect to `/terms` (safe to delete if not needed). |

---

## Project Structure

```text
privacy/
├── index.html              # Home page (/)
├── terms.html              # Redirect to /terms
├── README.md
├── ranker/
│   └── index.html          # Global Top 100 Ranker (/ranker)
├── privacy/
│   └── index.html          # Privacy Policy (/privacy)
├── terms/
│   └── index.html          # Terms of Service (/terms)
└── assets/
    ├── badges/             # trophy.png, crown.png
    ├── images/             # logo.png, app-icon.png, icon.svg
    ├── obstacles/          # asteroid, meteor, mine, rotator, mover
    ├── planets/            # 8 unlockable planet sprites
    ├── powerups/           # shield, slowmo, magnet, double-coins
    ├── rewards/            # coin, star, crystal, diamond
    ├── scenes/             # 5 deep-space background scenes
    └── ships/              # All 10 playable spacecraft sprites
```

---

## Local Preview

- **Direct file preview**: Open `index.html` directly in any browser. Relative asset paths and a built-in `file://` route helper keep images and page navigation working without a server.
- **Local static server** (recommended to test `/ranker`, `/privacy`, and `/terms` clean URLs):
  ```sh
  python -m http.server 8080
  ```
  Then open `http://localhost:8080`.

---

## Pre-Launch Checklist

Before publishing to Google Play Console, Apple App Store Connect, or a public domain, update these two placeholders:

1. **iOS App Store URL**: Replace `https://apps.apple.com/app/id0000000000` in `index.html` (hero and bottom CTA download buttons) with your live App Store link once created in App Store Connect. *(The Google Play button already points to `com.orbitrush.battleship`.)*
2. **Developer Support Email**: Replace `support@orbitrushgame.com` (and remove the italic reminder text beside it) in Section 10 of `privacy/index.html` and `terms/index.html` with your active support email address.

---

## Deployment

This site requires **no build step** and makes no third-party font or analytics requests. Deploy the root directory directly to **Cloudflare Pages**, **Netlify**, **Vercel**, **GitHub Pages**, or a **Render Static Site**:

- **Build command**: *(none)*
- **Publish / Output directory**: `.` (repository root)

> **CORS Note**: The `/ranker` page fetches `GET https://backend-game-g58v.onrender.com/api/leaderboard` from the browser. Ensure your leaderboard backend permits `GET` requests from your hosted website origin.
