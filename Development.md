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

The toolbar icons and the startup script ship in the page. On a fresh guest visit, the browser can load one chart cover without waiting for a separate script or stylesheet. A signed-in visit starts one profile read instead. Search reuses unchanged rows, and a malformed saved entry can be skipped during recovery. Help and the story editor load separately on first use. [Startup and search](https://github.com/sr3m/sonexo/blob/main/docs/README.md#startup-and-search)

## iOS and iPadOS

Open [Sonexo.xcodeproj](https://github.com/sr3m/sonexo/tree/main/ios/Sonexo.xcodeproj) with Xcode 16 or newer. Run the Sonexo scheme on iPhone or iPad with iOS or iPadOS 17 or newer. Choose your signing team for physical devices. The app loads the live Sonexo map. Its native catalog ships with the app and can be searched offline. To test that path in Debug, add `-SonexoShortcut catalog` to the launch arguments.

Use **⌘F** for search, **⌘O** for My Orbit and **⌘L** for the catalog. Check layout during rotation, the native share sheet on iPad and recovery after a lost connection. See [mobile setup and automated checks](https://github.com/sr3m/sonexo/blob/main/docs/README.md#ios-and-ipados).

Run `node ios/Tests/webkit.mjs` for synchronized lyrics in both device layouts. The test uses synthetic timing data and an isolated player. On a device, open **Lyrics**, rotate during playback and check that the active line stays visible. Open and dismiss the native catalog, then confirm that the reader follows playback again. Check **Low Power Mode** and **Reduce Motion** separately.

Run `npx playwright install chromium firefox webkit` and `node scripts/orbit-motion.mjs` to check the shared renderer with local fixtures. On iPad, open **My Orbit → Discover**, rotate during a pinch and bring up the catalog. Dismiss it, open a planet, then leave and return to Sonexo. Verify that the Sun and moons keep their shape and resume moving. Repeat with Reduce Motion enabled to verify that the view stays still.

In build 9, the catalog and public share shortcuts create the web player only after dismissal on a cold launch. Check that the catalog stays responsive while typing an artist and track together. When opening the map directly, check that search works while artwork is still loading. With the matching web update, open the catalog during playback and check that map motion pauses and resumes without resetting the song. Try Low Power Mode and confirm that decorative effects return when you turn it off.

Choose **More options → Share Sonexo web** or touch and hold the app icon after the first launch. The share sheet sends only the public homepage. Use `-SonexoShortcut share` in Debug to test the shortcut. The native offline catalog requires an Xcode build or a TestFlight invite.

Build 8 adds [provider sign-in](https://github.com/sr3m/sonexo/wiki/Accounts#sign-in-on-iphone-and-ipad) through the system browser. Cancel once, then sign in with an existing test account. Check a saved song after returning to the app and after relaunch. Verify that signing out in the app leaves the browser session intact.

Native build 7 includes the WebKit PiP event relay. Test two consecutive song changes with the floating video visible after leaving Sonexo. Verify a manual pause, the end of an album and the continuous playback switch for a single song.

Test **⋯ → Background play** with an active YouTube video and an installed destination app. Check the selected video and timestamp, cancellation, missing apps and returning without overlapping audio. The [iOS player handoff](https://github.com/sr3m/sonexo/wiki/Playback#youtube-on-iphone-and-ipad) uses a universal link. The official YouTube app handles background playback under the listener’s plan.

Use `node scripts/ios-icon.mjs --check` to verify the app icon against the Apple touch icon and the launch mark against the brand squircle. Run the same command without `--check` to rebuild both assets. iOS masks the app icon. The launch mark has transparent corners. The Android maskable artwork has its own margins.

When the app opens directly into the map, SwiftUI draws the My Orbit spiral galaxy behind the squircle during the initial load. Check both orientations, Reduce Motion and the transition into the map. **Offline catalog** hides the galaxy while the sheet is open. Confirm it stays off during errors, **Retry**, later navigations and direct catalog or share shortcuts.

## CarPlay development

Build 11 includes the **Sonexo CarPlay** scheme for the existing iPhone app. Use the standard **Sonexo** scheme for automatic signing. For a vehicle, follow [CarPlay setup and tests](https://github.com/sr3m/sonexo/blob/main/docs/README.md#carplay-audio) to configure Apple’s audio entitlement, manual provisioning and MusicKit. Deploy the web bridge to update the current map, My Orbit and upcoming tracks.

Run `node scripts/ios-carplay.mjs` after catalog, YouTube reference or ranking edits. Verify YouTube Music link acceptance and refusal from the car display, including when Sonexo lacks Music access. On an iPhone simulator, add `-SonexoCarPlayPreview maps` to inspect the template data with sample songs. Recheck Now Playing, steering-wheel controls, sign-out and reconnection on a provisioned iPhone.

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

### Offline technical manual

Download the 1.2.0 [PDF](https://github.com/sr3m/sonexo/releases/download/v1.2.0/Sonexo-Manual.pdf) or [EPUB](https://github.com/sr3m/sonexo/releases/download/v1.2.0/Sonexo-Manual.epub) from the release. The same files live in `docs/`. In **Affinity → Song similarity models**, check what each evaluation hides. Run `node scripts/evaluate-affinity.mjs` from the repository root with Node.js 26 to repeat it locally. Use the same catalog, script and filters for both runs.

## Sync local copies

After deployment, [update the local application and wiki](https://github.com/sr3m/sonexo/blob/main/docs/README.md#sync-local-copies). Check the remote, branch and working tree in each clone. Use a fast-forward update on `main` for Sonexo and `master` for the wiki. Stop if there are local edits or divergent commits. Compare the application commit with the [live build](https://www.sonexo.app/version.json) and the wiki commit with its own remote.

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
5. Run `npx playwright install chromium` once and `npm run perf` before release. Inspect the [performance budgets](https://github.com/sr3m/sonexo/blob/main/docs/README.md#speed-insights). Check all three layouts, including the touch tablet at 820 × 1180. Test a signed-in return separately and close Help while the module is loading. After deployment compare the production P75 Real Experience Score against the **above 95** target for desktop and mobile separately, using matching time windows.
6. Web Analytics and Speed Insights apply to the production HTTPS home page. Development, previews, parameters, fragments and galaxy links are excluded. Check GPC and DNT preferences.

[API and troubleshooting](https://github.com/sr3m/sonexo/wiki/API) · [Scripts and dependencies](https://github.com/sr3m/sonexo/blob/534c0835cb661aa2c2a669e4b26d01c34022e06d/package.json) · [Vercel configuration](https://github.com/sr3m/sonexo/blob/534c0835cb661aa2c2a669e4b26d01c34022e06d/vercel.json) · [Code index](https://github.com/sr3m/sonexo/blob/main/docs/README.md#code-index)

---

[Camera and performance](https://github.com/sr3m/sonexo/wiki/Map)  ←  **8 of 9**  →  [API and troubleshooting](https://github.com/sr3m/sonexo/wiki/API)

## Search and render costs

Local search builds its popularity index on first use. It checks the first term before assembling full comparison strings and creates album records only for matches. Playlist import materializes only requested tracks. Artist portraits share one visibility observer per render batch. Streaming transitions skip empty preview resets.
