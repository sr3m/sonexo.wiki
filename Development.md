[Home](https://github.com/sr3m/sonexo/wiki)  /  Development and testing  ·  [Open Sonexo](https://www.sonexo.app/)

## Install and run

Use Node.js 26 and npm. Run these commands from the directory where you keep projects.

~~~bash
git clone https://github.com/sr3m/sonexo.git sonexo
cd sonexo
npm ci
npm run dev
~~~

Open the URL printed by `npm run dev`. It uses the first free port from 3000 through 3010 unless you set `PORT`. Reload for client edits. Restart for server or build changes. In-memory test accounts and local links last until restart. The bundled catalog supports map and comparison tests. External sources and audio require connectivity.

Use `npm run dev:production` for a minified local preview on [127.0.0.1:3200](http://127.0.0.1:3200/#profile). Confirm your profile name once on www.sonexo.app. The website keeps your session and data. The local library and My Orbit start empty, stay in that tab and clear on local sign-out. See [local name confirmation](https://github.com/sr3m/sonexo/blob/main/docs/README.md#local-name-confirmation).

Run `npm test` and `npm run build` in a second terminal at the repository root. Stop development before starting `npm start` on the same port.

Vercel uses `npm ci` and removes the unsupported `cache-dir` setting before npm runs. Sonexo approves the install script for one exact version of esbuild. When upgrading it, review the new script and update the approval as described in the [development guide](https://github.com/sr3m/sonexo/blob/main/docs/README.md#server-and-tests).

## Find the relevant code

| Change | Start here | Verify |
|---|---|---|
| Add a source | [Catalog](https://github.com/sr3m/sonexo/blob/534c0835cb661aa2c2a669e4b26d01c34022e06d/src/services/catalog.js) and [directories](https://github.com/sr3m/sonexo/blob/534c0835cb661aa2c2a669e4b26d01c34022e06d/server/genre-catalog.js) | IDs, editions, optional fields and partial results |
| Recommendations | [Affinity](https://github.com/sr3m/sonexo/blob/534c0835cb661aa2c2a669e4b26d01c34022e06d/src/core/affinity.js) and [versions](https://github.com/sr3m/sonexo/blob/534c0835cb661aa2c2a669e4b26d01c34022e06d/src/core/versions.js) | Compare, first layer, star, shuffle and Loop |
| View | [Map](https://github.com/sr3m/sonexo/blob/534c0835cb661aa2c2a669e4b26d01c34022e06d/src/features/map/network.js) and [motion](https://github.com/sr3m/sonexo/blob/534c0835cb661aa2c2a669e4b26d01c34022e06d/src/features/motion/motion.js) | Links during rotation, history and gestures |
| Track change | [Session](https://github.com/sr3m/sonexo/blob/534c0835cb661aa2c2a669e4b26d01c34022e06d/src/features/player/affinity-loop.js) and [audio](https://github.com/sr3m/sonexo/blob/534c0835cb661aa2c2a669e4b26d01c34022e06d/src/features/player/audio-session.js) | Pending and confirmed tracks, recovery |
| Personal data | [Orbit](https://github.com/sr3m/sonexo/blob/534c0835cb661aa2c2a669e4b26d01c34022e06d/src/core/orbit.js) and [storage](https://github.com/sr3m/sonexo/blob/534c0835cb661aa2c2a669e4b26d01c34022e06d/server/profiles.js) | Retries, concurrent writes and profile isolation |

The [build](https://github.com/sr3m/sonexo/blob/534c0835cb661aa2c2a669e4b26d01c34022e06d/build.mjs) assembles scripts and styles in explicit order. Check that new files reach the bundle. The [client entry point](https://github.com/sr3m/sonexo/blob/534c0835cb661aa2c2a669e4b26d01c34022e06d/src/main.js) starts the UI. The [local server](https://github.com/sr3m/sonexo/blob/534c0835cb661aa2c2a669e4b26d01c34022e06d/server.mjs) shares production handlers. Vercel runs `npm run build`, serves `dist` and routes galaxy paths to the home page. Versioned `/assets` requests with a twelve-digit hexadecimal `v` parameter receive one day of caching.

## Optional services

| Feature | Configuration |
|---|---|
| Profiles and galaxies | `BLOB_READ_WRITE_TOKEN` for private storage and `SONEXO_BLOB_READER` for internal reads where required. Use separate server-only values. |
| Google | `SONEXO_GOOGLE_CLIENT_ID` and authorized origins. With `SONEXO_GOOGLE_CLIENT_SECRET` use code and PKCE. Register the HTTPS `/api/auth` callback for each domain. |
| Apple sign-in | `SONEXO_APPLE_SERVICE_ID`, `SONEXO_APPLE_TEAM_ID`, `SONEXO_APPLE_KEY_ID`, `SONEXO_APPLE_PRIVATE_KEY`. Check domain and callback. |
| Apple Music | `SONEXO_MUSICKIT_TEAM_ID`, `SONEXO_MUSICKIT_KEY_ID`, `SONEXO_MUSICKIT_PRIVATE_KEY`, `SONEXO_MUSICKIT_ORIGINS` for signing. A fixed `SONEXO_MUSICKIT_WEB_TOKEN` is visible to clients. |
| Spotify | Register `https://www.sonexo.app/`. For private playback keep public access paused and configure the profile restriction and encryption key in [Spotify sign-in and playback](https://github.com/sr3m/sonexo/blob/main/docs/README.md#spotify-sign-in-and-playback). |
| YouTube | `SONEXO_YOUTUBE_API_KEY` for server reads and `SONEXO_YOUTUBE_CLIENT_ID` for private export using YouTube Data API v3. |

Keep secrets out of source, bundles and issue screenshots. Rebuild when client IDs change and verify the deployed origin.

## Versioning

[v1.1.0](https://github.com/sr3m/sonexo/releases/tag/v1.1.0) was the first tagged release. [Changelog](https://github.com/sr3m/sonexo/blob/main/CHANGELOG.md) tracks pending changes. Run `npm run cambio` for local counts and check the [Live build](https://www.sonexo.app/version.json) for the deployed commit and counters. Write GitHub documentation, change descriptions and release notes in English. Keep command identifiers unchanged.

| Scope | Command | Effect |
|---|---|---|
| Small fix | `npm run cambio -- menor "Describe the fix"` | Ten advance 1.1.0 to 1.1.1. |
| Important improvement | `npm run cambio -- importante "Describe the improvement"` | Accumulates until the team closes a group. |
| Group | `npm run cambio -- grupo` | 1.1.3 becomes 1.2.0. Pending minor work carries over. |
| Fundamental redesign | `npm run cambio -- radical "Describe the redesign"` | 1.2.4 becomes 2.0.0 and closes every pending entry. |

Count one change across its commits, tests and documentation. Update both READMEs and affected wiki pages. Verify tests and build, then tag the deployed commit when the number changes. Preserve old tags and link the release from Home. See [release procedure](https://github.com/sr3m/sonexo/blob/main/docs/README.md#versioning) and [Performance measurements](https://github.com/sr3m/sonexo/blob/main/docs/README.md#performance-measurements).

## Playlist and TV regression tests

[search.js](https://github.com/sr3m/sonexo/blob/main/src/features/search/search.js) parses URLs and drops stale responses. [youtube.js](https://github.com/sr3m/sonexo/blob/main/api/youtube.js) uses the server key or public fallbacks. Export OAuth is independent. [orbit.js](https://github.com/sr3m/sonexo/blob/main/src/features/account/orbit.js) isolates temporary lists from profiles. The [orbit engine](https://github.com/sr3m/sonexo/blob/main/src/core/orbit.js) excludes planets from recommendations. [orbit-catalog.js](https://github.com/sr3m/sonexo/blob/main/src/features/account/orbit-catalog.js) enriches genre by artist and title. Imported video IDs belong to track copies and manual choices take priority. Reload skips temporary lists.

~~~bash
node --test tests/playlist-import.test.mjs tests/youtube-resolver.test.mjs
node --test tests/music-search.test.mjs tests/orbit*.test.mjs tests/tv-*.test.mjs
~~~

Check order, planets, moons, partial lists, return from Explore and closing without adding favorites. Change search text during a request to test stale results. Test direct WebRTC, encrypted compatibility state and user-initiated tab capture separately.

## Before publishing

1. Test signed-out startup, both UI languages, home icon, public guides, sitemap and examples.
2. Compare missing and measured-zero signals. Switch genres during loading.
3. Check a preview, transition, unavailable track and tab return. Repeat with the mobile keyboard and video open.
4. Use test profiles for linking and concurrent saves. Open a public map signed out. Keep credentials and private links out of reports.
5. Run `npx playwright install chromium` once and `npm run perf` before release. Inspect the [performance budgets](https://github.com/sr3m/sonexo/blob/main/docs/README.md#speed-insights). After deployment compare the production P75 Real Experience Score against the **above 90** target for desktop and mobile separately, using matching time windows.
6. Web Analytics and Speed Insights apply to the production HTTPS home page. Development, previews, parameters, fragments and galaxy links are excluded. Check GPC and DNT preferences.

[API and troubleshooting](https://github.com/sr3m/sonexo/wiki/API) · [Scripts and dependencies](https://github.com/sr3m/sonexo/blob/534c0835cb661aa2c2a669e4b26d01c34022e06d/package.json) · [Vercel configuration](https://github.com/sr3m/sonexo/blob/534c0835cb661aa2c2a669e4b26d01c34022e06d/vercel.json) · [Code index](https://github.com/sr3m/sonexo/blob/main/docs/README.md#code-index)

---

[Camera and performance](https://github.com/sr3m/sonexo/wiki/Map)  ←  **8 of 9**  →  [API and troubleshooting](https://github.com/sr3m/sonexo/wiki/API)

## Search and render costs

Local search builds its popularity index on first use. It checks the first term before assembling full comparison strings and creates album records only for matches. Playlist import materializes only requested tracks. Artist portraits share one visibility observer per render batch. Streaming transitions skip empty preview resets.
