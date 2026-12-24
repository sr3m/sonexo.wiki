[Home](https://github.com/sr3m/sonexo/wiki)  /  API and troubleshooting  ·  [Open Sonexo](https://www.sonexo.app/)

## Playlist reads and TV pairing

| Request | Input | Result |
|---|---|---|
| GET `/api/youtube?playlist=ID` | A standard playlist ID contains 10–100 ASCII letters, digits, hyphens or underscores. | `videos` contains `id`, `title` and `channel`. `partial` flags possible omissions. |
| POST `/api/galaxy?tv=1` | Encrypted TV signaling or latest encrypted compatibility state | Signaling expires after 180 seconds and state after 30 seconds. |

With a server key the importer reads up to two pages of 50. Public fallbacks check desktop and mobile YouTube data, then the smaller Atom feed. Atom always marks results partial. The server deduplicates IDs and the client groups equivalent recordings.

Check identifiers and extra parameters for 400, origin and method for 403 or 405, and signed-out visibility for 404. Public sources may also return no usable data. A 429 indicates the limit of 30 playlist requests per minute per instance. Wait before retrying. For 503 check connectivity and upstream availability.

[YouTube handler](https://github.com/sr3m/sonexo/blob/main/api/youtube.js) · [TV signaling](https://github.com/sr3m/sonexo/blob/main/server/tv-signal.js) · [Playlists and galaxies](https://github.com/sr3m/sonexo/wiki/Playlists)

## HTTP reference

These application routes work with the local server in [Development and testing](https://github.com/sr3m/sonexo/wiki/Development). Route names link to the documented handlers.

| Route | Method and input | Response or effect |
|---|---|---|
| [/api/chart](https://github.com/sr3m/sonexo/blob/af807409f22ad6caeebebbbff3e01e14bda3f5a9/api/chart.js) | GET or HEAD | Dated global Top 50, source and tracks with rank, title and artist. Legacy first-place fields remain available. |
| [/api/artists](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/api/artists.js) | GET or HEAD | Top three Billboard Artist 100 entries in order, date and source. `snapshot=true` indicates fallback data. |
| [/api/streams](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/api/streams.js) | GET or HEAD, optional artist | Cumulative artist and track plays. Individual reports require a supported ID. |
| [/api/search](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/api/search.js) | GET with one of term, artist, id, artistId or genre | Catalog, artist, ID or genre lookup. Normalized term and artist inputs allow 2–140 characters. |
| [/api/lyrics](https://github.com/sr3m/sonexo/blob/main/api/lyrics.js) | GET or HEAD with artist, title and optional album | Plain lyrics, instrumental flag, source and optional `cues`. Each cue has `time` in seconds from the start, `text` and optional `words` with absolute times and text. Empty text marks a break. No match returns 404. |
| [/api/preview](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/api/preview.js) | GET or HEAD with artist, title and optional album, appleId, country, play=1 | Metadata or a 307 redirect to Apple audio. Invalid request 400, missing preview 404, catalog error 502. |
| [/api/youtube](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/api/youtube.js) | GET with artist, title and optional artistId, mbid, details=1, exclude | Preferred ID and alternatives. Details include up to five candidates. Exclude accepts up to five comma-separated IDs. |
| [/api/musickit](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/api/musickit.js) | GET from the app | Developer token and expiration. Signing failure returns 503. Private keys stay on the server. |
| [/api/galaxy](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/api/galaxy.js) | POST a public selection or GET with id | Map code or selection. Public paths use g followed by twelve code characters. The request can include the first-orbit positions, accent color and highlighted index. |
| POST `/api/galaxy` | [Shared orbit](https://github.com/sr3m/sonexo/blob/main/docs/README.md#shared-orbits) with `view`, `orbit` and `albums` | Immutable public link for up to 500 combined entries and 512 KiB. The preview shows up to eight covers around a Sun. |
| GET or HEAD `/g…` | Public galaxy page | HTML includes the song title, artist and [link preview metadata](https://github.com/sr3m/sonexo/blob/main/docs/README.md#link-previews) before JavaScript runs. |
| GET or HEAD `/g…/preview.jpg` | First-orbit snapshot | A 1200 × 760 JPEG. Missing covers use color gradients with a shorter cache lifetime. |
| [/api/profile](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/api/profile.js) | Same-origin POST with JSON | Providers, registration, sessions, preferences and private activity. |
| [/api/auth](https://github.com/sr3m/sonexo/blob/main/api/auth.js) | Identity callback or GET with `mobile` challenge and `lang` | Handles sign-in or linking. A mobile sign-in request opens the provider chooser. |
| POST [/api/profile](https://github.com/sr3m/sonexo/blob/main/server/profiles.js) | Same-origin JSON with action `mobileRedeem`, code and verifier | Sets an HttpOnly session cookie for the [iPhone or iPad app](https://github.com/sr3m/sonexo/blob/main/docs/README.md#sign-in-on-iphone-and-ipad). The code expires after 90 seconds and works once. |

## Sonexo Native

On www.sonexo.app, the [desktop API](https://github.com/sr3m/sonexo/blob/main/docs/README.md#sonexo-native) supports read-only music imports after explicit approval from a profile with Google sign-in. A grant lasts 15 minutes. Imported copies remain on the device after access expires. The local browser preview described in [Development](https://github.com/sr3m/sonexo/wiki/Development) receives only the confirmed display name.

| Route | Purpose |
|---|---|
| GET `/api/desktop/config` | Read protocol version and scope. |
| GET and POST `/api/desktop/authorize` | Review and accept or decline the request. |
| POST `/api/desktop/token` | Exchange the approved code for a short-lived grant. |
| GET `/api/desktop/orbit` | Read My Orbit, likes, counts, saved songs, albums and playlists. |
| POST `/api/desktop/revoke` | End read access. |

## Local read examples

```bash
base='http://127.0.0.1:3000'
curl -i "$base/api/chart"
curl -i "$base/api/artists"
curl -iG "$base/api/search" --data-urlencode 'genre=bachata'
curl -iG "$base/api/preview" --data-urlencode 'artist=The Weeknd' --data-urlencode 'title=Blinding Lights'
```

Check status first, then dates, sources and IDs. Regional data changes over time. A chart can be a snapshot. In-memory caches belong to individual instances.

### Incomplete genre results

The [directory](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/server/genre-catalog.js) combines up to 100 iTunes rows from category lists or searches with up to 50 unique ListenBrainz IDs. Responses contain `tag`, `results` and `partial`. One source can succeed independently. The client checks the tag and queries MusicBrainz separately. Merging editions or adding matches can change the visible total.

### Profile synchronization

Private Spotify authorization, renewal and unlinking use the existing session through `/api/profile`. The server checks eligibility on every action. Only the token action and the initial link return a short-lived access token.

- `providers` lists enabled methods. `authorize` starts identity verification. `register` and `login` manage local accounts. `read` returns session state and revision.
- `update` requires a name, current revision and supported edits. Saving advances the revision. `orbit` accepts batches of 1–16 identified like, play, search or clear events. Retries can be acknowledged without counting plays twice.
- `logout` ends the session. `delete` removes the account after the original method's checks. Never use deletion as a connectivity test.

| Status | Check |
|---|---|
| 400 | Fields, lengths, IDs, parameter count and batch size |
| 401 | Session and identity confirmation |
| 409 | Taken username, linked identity or stale revision. Reload before reconciling stale writes. |
| 413 | Activity payload and final profile size. Splitting a batch helps only with the former. |
| 429 | Wait before retrying and avoid repeated parallel requests. |
| 502 or 503 | Upstream service, signing configuration or private storage for the route |

Reports should include view, browser, orientation, steps, expected result, HTTP status and approximate time. Remove cookies, authorization codes, tokens and private content.

### Source code

[server.mjs](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/server.mjs) · [profiles.js](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/server/profiles.js) · [private-json.js](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/server/private-json.js)

---

[Development and testing](https://github.com/sr3m/sonexo/wiki/Development)  ←  **9 of 9**  →  [Home](https://github.com/sr3m/sonexo/wiki)
