[Home](https://github.com/sr3m/sonexo/wiki)  /  Playlists and galaxies  ·  [Open Sonexo](https://www.sonexo.app/)

## Import a YouTube playlist

1. Copy a public or unlisted YouTube or YouTube Music playlist URL. A video URL must retain `list=`.
2. Open **More → Import YouTube playlist**, paste the link and choose **Create galaxy**. The import button also appears under **My library → My playlists** and in personal or similar playlists. Alternatively paste the URL into **Search** and press Enter.
3. Open **View list** to check the unique track count, review the order, play individual songs or like them.
4. Zoom in for moons or out for more connections. **Explore** opens a song map and lets you return during the session.

| Object | Meaning |
|---|---|
| Playlist Sun | The current temporary import |
| Planet | A recording, keeping the first edition recognized as the same recording |
| Moon | An outside suggestion. Sparse metadata may leave a planet without moons. |
| Link | Musical affinity based on available data, independent of playlist position |

**In order** plays A, B, C for an import of A, B, A, C when Sonexo detects the repeat. Moons stay outside that queue. The affinity route reorders the list. **Affinity Loop** can follow recommendations beyond it.

### YouTube Mix

Keep the starting video in a Mix link such as `watch?v=…&list=RDMM&start_radio=1`. When the personalized list is unavailable, Sonexo can offer public radio for that video. If only the opening track is available, Sonexo can build a mix from its musical neighbors.

### Limits and privacy

Sonexo processes up to 100 videos. A partial list may have more entries. Deleted, unavailable or poorly described videos can be skipped. Ambiguous titles may yield approximate matches. If nothing appears, try opening the source while signed out. Private lists are inaccessible through this method.

The server receives the list ID. Importing requires no YouTube write permission. Reopen the link after a reload to rebuild the temporary galaxy. Importing leaves favorites untouched. Individual likes and plays follow normal profile rules.

[Implementation and tests](https://github.com/sr3m/sonexo/blob/main/docs/README.md#from-playlist-to-galaxy) · [API and troubleshooting](https://github.com/sr3m/sonexo/wiki/API)

## What to save

| Goal | Action | Result |
|---|---|---|
| Track or album | Save it | Library entry that preserves the album as a unit |
| Personal ranking | Tap the heart | Updates My Orbit |
| Similar songs | Open Similar playlist | Up to 15 related tracks |
| Recent session | Create a recently played list | 5, 10, 20 or 50 distinct tracks in playback order when available |
| Map | Select the bookmark, choose **Save galaxy** and confirm its name | A thumbnail under Saved. Use the pencil to rename it. |

Similar playlists start with first-level links and fill from the catalog. They exclude the starting album and repeated versions. Each score uses the original reference and current settings. Older rows without a reference may lack data. Remove tracks, rename the mix or play similar songs. The browser retains the latest mix under Saved.

## Export a playlist

Check editions and the playlist name, select a destination and authorize it if requested. Compare the confirmed count with the selection. Check missing tracks and whether the destination list already exists before retrying an interrupted export.

| Destination | What to expect |
|---|---|
| Apple Music | Matches in the subscriber's storefront. Other territories may have different editions. |
| Spotify | Separate `playlist-modify-private` permission. Ambiguous matches are skipped. |
| YouTube private playlist | Google authorization and ordered video inserts. YouTube Music displays items recognized as music. |
| YouTube Queue from My Orbit | Up to 100 distinct videos. Above 100 songs, choose the most played or a random selection. |
| YouTube Queue from a song | Starts with the playing song or the selected song when idle. Direct connections follow by affinity, then additional matches fill up to 20 unique videos. Choose another video if the first song is unavailable. |
| Open in YouTube | A temporary queue of available IDs. The receiving client decides how to handle it. |
| Copy or TXT | One artist - title reference per line for review or [Soundiiz](https://soundiiz.com/). No audio is included. |

## What a shared galaxy reveals

**Anyone with the link can open the map.** The server validates the center, up to eight first-orbit links and affinity indicators. The name you give a saved map stays private.

On larger web screens, open the [player’s Share menu](https://github.com/sr3m/sonexo/wiki/Playback#share-from-the-player) to preview the galaxy. **Share link** and **Copy link** use the same URL. A chat that supports previews can show **For Now's Galaxy** for *For Now* by Thornhill, along with a snapshot of the galaxy. The snapshot uses the positions, accent color and gold highlight from the first orbit. The same selection and layout reuse a code. Earlier short links use a default orbit. A chat may keep a previously cached preview.

Short links start with `/g`. Older `#g=` fragments still work. Local in-memory codes expire when Node restarts. Test public links signed out and compare the center and first connections. Recipients can explore with different framing and catalog data.

### Source code

[mix.js](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/src/features/playlist/mix.js) · [transfer.js](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/src/features/playlist/transfer.js) · [apple-export.js](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/src/services/apple-export.js) · [spotify.js](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/src/services/spotify.js) · [youtube-export.js](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/src/services/youtube-export.js) · [galaxy.js](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/api/galaxy.js)

---

[Playback and video](https://github.com/sr3m/sonexo/wiki/Playback)  ←  **6 of 9**  →  [Camera and performance](https://github.com/sr3m/sonexo/wiki/Map)
