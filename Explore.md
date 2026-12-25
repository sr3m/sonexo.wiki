[Home](https://github.com/sr3m/sonexo/wiki)  /  Explore the catalog  ·  [Open Sonexo](https://www.sonexo.app/)

## Start with a playlist

Paste a YouTube or YouTube Music playlist URL into **Search**. Video links work if they contain `list=`. Choose **Import YouTube playlist** or press Enter. Changing the query discards the previous response. Clear the field to see the Top 50 or recent searches. See [Playlists and galaxies](https://github.com/sr3m/sonexo/wiki/Playlists) for playback options and import limits.

## Choose a starting point

Open Sonexo or select the logo to draw a song. With saved songs, each pair of home draws includes a random favorite or bookmark and a random related song outside your saved library, in random order. Refreshing a personal home suggestion draws again. Explicit selections and active loops keep their playback state. Guests and accounts without saved songs draw from Spotify's global Top 50. If no match qualifies, the saved song opens. Personal picks do not consume the chart rotation. Each device works through a round without repeats, even when rankings shift. The next round avoids starting with the last track. Returning from another tab keeps the current session. Click the badge to see the chart. If the daily Kworb refresh fails, check the date of the last good chart or bundled snapshot.

Press **/** or tap the magnifying glass. Choose a language in the header or **More options**. Automatic mode uses the first supported device language and falls back to Spanish. Switching the interface language preserves playback and scores. The song language filter is independent.

On mobile, **Adjust affinity** appears just below **Saved** in **More options → Your music**. Pinch the map with two fingers to zoom. On desktop, use the toolbar or mouse wheel.

In **More options**, select a section such as **Saved**. Use the arrow at the top left to return to the previous menu. **×** closes all menu levels. The arrows beside the logo still move between maps.

| View | Try this |
|---|---|
| Songs | Search by title or artist. Tap once to inspect a card, again to center it, or press ▶ to listen. |
| Albums | Center a cover, then double-click or double-tap it to see the track list. Check the edition before comparing albums. |
| Artists | Follow the current performer or start from the top three on Billboard Artist 100. Select the center or **Top 10** to open the song tree. |
| Genres | Follow the current genre or search for a family by English or Spanish name or alias. Select the center to filter by title, album or artist. |

Artist search checks local data first. With at least two characters and no exact match, it waits 550 ms before querying iTunes. Billboard rank, lifetime streams and affinity measure different things. A catalog may return fewer than ten songs.

## Artist photos

Search, the artist map, Top 10 and [My Orbit](https://github.com/sr3m/sonexo/wiki/My-Orbit) share portraits. Open **Songs** on an artist card and click the photo beside the name to visit the source profile. Viewing photos requires no account link.

The server checks known Spotify and Apple Music IDs before falling back to Deezer. With a name alone it looks for an exact Deezer match, then searches Apple. Ambiguous matches and image errors show initials. Providers may publish different photos with unknown capture dates. Each cache layer keeps successful lookups for up to 12 hours and misses for 15 minutes. The browser loads visible portraits with up to three simultaneous requests, or one in data saver mode.

## Recognize a genre

Follow the maracas for Latin music, the palm tree for Tropical music and the guitar for Bachata. The 104 genres and subgenres have individual icons in both languages. Search results and the song panel use the same symbols. The waveform opens the general genre index. A music note identifies an unfamiliar catalog label.

Sonexo uses the Apple Music category for a song or its release and adds editorial detail for individual recordings. For example, select [Blinding Lights](https://www.sonexo.app/#ejemplo=blinding-lights) and open **Genres**. The headphones mark **R&B**, the category Apple calls R&B/Soul on [After Hours](https://music.apple.com/us/album/after-hours/1499385848). Spotify chart rankings and stream totals affect ordering only.

[Download the Sonexo 1.1.12 genre review](https://github.com/sr3m/sonexo/releases/download/v1.1.12/Sonexo-1.1.12-genre-review.html) and open the HTML file in a browser. Search all 582 entries, compare their previous and current genres, or choose **Release only** to see the three songs that use the release category.

## How genre results grow

Try **Latin → Tropical → Bachata → Urban Bachata**. Parents include descendants. A cross-link such as Post-rock to Shoegaze lets you navigate without merging their catalogs. Link weights order the tree.

1. The center and panel share the initial list. Counts can change while the panel is closed.
2. MusicBrainz runs alongside the iTunes and ListenBrainz directory. MusicBrainz checks up to 30 results for a normalized tag with positive votes. The client processes up to 150 directory rows. Results may overlap.
3. Sonexo merges tracks by key and tags each recording individually. Responses from branches you have left are ignored.
4. A search in progress may still return songs. A failed lookup without tracks differs from an empty result. Retry or visit the parent genre. The client discards partial and empty directory results from cache so a retry can fetch fresh data.

Switch quickly from Bachata to Rock and back. The count should match the visible center and the panel. Use **Surprise me** to jump to another genre with songs.

### Source code

[network-search.js](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/src/features/search/network-search.js) · [musical-network.js](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/src/core/musical-network.js) · [artist-tree.js](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/src/features/map/artist-tree.js) · [global.js](https://github.com/sr3m/sonexo/blob/af807409f22ad6caeebebbbff3e01e14bda3f5a9/src/features/charts/global.js)

---

[Home](https://github.com/sr3m/sonexo/wiki)  ←  **1 of 9**  →  [Affinity and Loop](https://github.com/sr3m/sonexo/wiki/Affinity)
