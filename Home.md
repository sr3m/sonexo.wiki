**[Open Sonexo](https://www.sonexo.app/)** · [Source](https://github.com/sr3m/sonexo) · [Technical manual](https://github.com/sr3m/sonexo/blob/main/docs/README.md) · [Download the PDF](https://raw.githubusercontent.com/sr3m/sonexo/main/docs/Sonexo-Manual.pdf) · [Download the EPUB](https://raw.githubusercontent.com/sr3m/sonexo/main/docs/Sonexo-Manual.epub) · [Issues](https://github.com/sr3m/sonexo/issues)

Sonexo turns a song into a map of recommendations. Pick a cover, play the track and open the star to see what connects it to its neighbors. You can also start with an album, genre or artist.

**Inside Sonexo 1.2.0** · [Read online](https://github.com/sr3m/sonexo/blob/main/docs/README.md) or use the PDF and EPUB editions linked above. Start with the [worked comparison](https://github.com/sr3m/sonexo/blob/main/docs/README.md#a-worked-comparison), [volume normalization](https://github.com/sr3m/sonexo/blob/main/docs/README.md#volume-normalization) or [updating local copies](https://github.com/sr3m/sonexo/wiki/Development#sync-local-copies).

## First steps

1. Open [Find similar songs](https://www.sonexo.app/en/find-similar-songs) and choose an example. Check the artist and edition.
2. Open the strongest match to inspect its evidence. In **Compare**, keep the same pair and adjust the tempo weight to see how the score changes.
3. Try **Shuffle Affinity** to refresh suggestions or **Affinity Loop** to move the center with the music.
4. Tap the heart to bring a song into **My Orbit**. Use **Share** to send the map to a friend.

## Find a guide

| Guide | What you can learn |
|---|---|
| [Explore the catalog](https://github.com/sr3m/sonexo/wiki/Explore) | Search, charts, the Top 10 and external catalogs |
| [iPhone and iPad app](https://github.com/sr3m/sonexo/wiki/Development#ios-and-ipados) | Run Sonexo in Xcode and browse the catalog offline |
| [Affinity and Loop](https://github.com/sr3m/sonexo/wiki/Affinity) | Scores, stars, comparisons and avoiding repeats |
| [My Orbit](https://github.com/sr3m/sonexo/wiki/My-Orbit) | Your musical gravity, personal ranking and listening routes |
| [Accounts and sync](https://github.com/sr3m/sonexo/wiki/Accounts) | Linking Google while keeping your original login and resolving conflicts |
| [Playback and video](https://github.com/sr3m/sonexo/wiki/Playback) | Previews, Apple Music, Spotify, YouTube, SoundCloud, lyrics and PiP |
| [Playlists and galaxies](https://github.com/sr3m/sonexo/wiki/Playlists) | Importing, saving, exporting and sharing a map |
| [Camera and performance](https://github.com/sr3m/sonexo/wiki/Map) | Gestures, themes, zoom and rendering costs |
| [Development and testing](https://github.com/sr3m/sonexo/wiki/Development) | Setup, optional services, regression tests and versioning |
| [API and troubleshooting](https://github.com/sr3m/sonexo/wiki/API) | HTTP contracts, errors and local checks |

## December 25, 2026

### Sonexo 1.2.0 · Song similarity

Individual song traits carry more weight than shared album tags. The model also learns which descriptors occur together and limits the influence of broad genres. Compare [the same recording pair](https://github.com/sr3m/sonexo/wiki/Affinity#reproduce-a-score) before and after changing a weight. See the [catalog evaluation](https://github.com/sr3m/sonexo/blob/v1.2.0/docs/README.md#song-similarity-models) for the improvements and the limits of those tests.

[Release notes](https://github.com/sr3m/sonexo/releases/tag/v1.2.0) · [Source revision](https://github.com/sr3m/sonexo/commit/46fcf5258c006e2e79e701e5cfc24b6560aca199) · [PDF](https://github.com/sr3m/sonexo/releases/download/v1.2.0/Sonexo-Manual.pdf) · [EPUB](https://github.com/sr3m/sonexo/releases/download/v1.2.0/Sonexo-Manual.epub)

### Sonexo 1.1.13 · Softer dust and faster camera tilts

Open [My Orbit](https://github.com/sr3m/sonexo/wiki/My-Orbit) and select a song. Watch the dust drift between its moons, then return to **Discover** and tilt the galaxy. The dust follows the curved paths and moves at a quarter of its previous speed.

Carina and Trifid skip the hidden star field at startup. Classic and Neon draw it once when needed. All four [themes](https://github.com/sr3m/sonexo/wiki/Map#customize-the-map) keep the twinkling stars and shooting star. The player builds its YouTube index on the first video lookup.

[Release notes](https://github.com/sr3m/sonexo/releases/tag/v1.1.13) · [Source revision](https://github.com/sr3m/sonexo/commit/8f6c8d0201648e4d66dd6140f1eeb885d0cd0319)

## December 24, 2026

### Sonexo 1.1.12 · Song genres, affinity and My Orbit

Open [Blinding Lights](https://www.sonexo.app/#ejemplo=blinding-lights) and select **Genres** to find all 30 songs by The Weeknd in the bundled catalog under **R&B**. The [catalog guide](https://github.com/sr3m/sonexo/wiki/Explore#recognize-a-genre) explains how Apple Music categories and related styles appear on the map.

The star marks the strongest direct match. Open [Best match](https://github.com/sr3m/sonexo/wiki/Affinity) to preview the next song that meets your playback settings. Tilt [My Orbit](https://github.com/sr3m/sonexo/wiki/My-Orbit) in 3D to see the dust curve around the Sun.

[Release notes](https://github.com/sr3m/sonexo/releases/tag/v1.1.12) · [Download the genre review](https://github.com/sr3m/sonexo/releases/download/v1.1.12/Sonexo-1.1.12-genre-review.html) · [Source revision](https://github.com/sr3m/sonexo/commit/3e298679310e56b847d11ac12855646fa5c658fd)

### Sonexo 1.1.11 · Adaptive orbits and customization

Zoom out in [My Orbit](https://github.com/sr3m/sonexo/wiki/My-Orbit#build-your-personal-map) to see the full collection. Distant planets become dots and most moons disappear. Zoom in or focus a planet to reveal its moons again.

In [More options → Customization](https://github.com/sr3m/sonexo/wiki/Map#customize-the-map), pair Classic, Neon, Carina or Trifid with circular or square covers. Sonexo remembers the two choices separately.

[Release notes](https://github.com/sr3m/sonexo/releases/tag/v1.1.11) · [Source revision](https://github.com/sr3m/sonexo/commit/335233dcb8dda45ac64e3899ee8a9a243f86234d)

### Sonexo 1.1.10 · Karaoke in galaxy colors

Tap [Lyrics](https://github.com/sr3m/sonexo/wiki/Playback#video-artwork-and-lyrics) beside Affinity Loop on your phone. The current line starts light and fills with the color of the galaxy connections as the song plays. The reader keeps the sung words in view even when a line wraps.

[Release notes](https://github.com/sr3m/sonexo/releases/tag/v1.1.10) · [Source revision](https://github.com/sr3m/sonexo/commit/0f97b4103a1ea957f8cfb43c72c0836baf6234db)

### Sonexo 1.1.9 · Centered lyrics and galaxy bookmarks

[Lyrics](https://github.com/sr3m/sonexo/wiki/Playback#video-artwork-and-lyrics) open just above the desktop player, even with a docked video. Drag the title bar to move the reader. Close and reopen it to restore its position and size. Use the bookmark beside **Share** to [save or update a galaxy](https://github.com/sr3m/sonexo/wiki/Playlists).

[Release notes](https://github.com/sr3m/sonexo/releases/tag/v1.1.9) · [Source revision](https://github.com/sr3m/sonexo/commit/d9cdf87866e56f993371a1e67c65e93a47a9e842)

## December 21, 2026

### Sonexo 1.1.8 · External playback controls

Use Previous and Next on supported [Now Playing screens](https://github.com/sr3m/sonexo/wiki/Playback#external-playback-controls) to change songs in the Sonexo queue.

[Release notes](https://github.com/sr3m/sonexo/releases/tag/v1.1.8) · [Source revision](https://github.com/sr3m/sonexo/commit/db3b8d32aa4950ec23b7eb088f0e618bfa05e3fe)

## December 19, 2026

### Sonexo 1.1.7 · Smoother orbits and adaptive resolution

The [map](https://github.com/sr3m/sonexo/wiki/Map) now draws smoother 3D guides between covers. Animations can exceed 60 fps on compatible screens. The map and [My Orbit](https://github.com/sr3m/sonexo/wiki/My-Orbit) adjust detail as the device load changes.

[Release notes](https://github.com/sr3m/sonexo/releases/tag/v1.1.7) · [Source revision](https://github.com/sr3m/sonexo/commit/e24d722d9300763cc2db8078de4fb5d66b8a12b0)

## December 16, 2026

### Sonexo 1.1.6 · Player controls and Affinity Loop

Find **Share** beside **Save**. Enable Affinity Loop to preview the next track in the [player](https://github.com/sr3m/sonexo/wiki/Playback#mobile-player).

[Release notes](https://github.com/sr3m/sonexo/releases/tag/v1.1.6) · [Source revision](https://github.com/sr3m/sonexo/commit/1d9494001a6b6ed6b17cf519cca3b812e0d54f0d)

### Sonexo 1.1.5 · Mobile player and My Orbit

Tap **Lyrics** beside Affinity Loop in the [mobile player](https://github.com/sr3m/sonexo/wiki/Playback#mobile-player). **Share** and **Save** are also on the player. Open **More (⋯)** for album details and casting. My Orbit can queue up to 100 YouTube videos.

[Release notes](https://github.com/sr3m/sonexo/releases/tag/v1.1.5) · [Source revision](https://github.com/sr3m/sonexo/commit/27b4d782ad6796c099eab2a78a230ba9e849407d)

### Sonexo 1.1.2 · Menu navigation and screen sharing

[Release notes](https://github.com/sr3m/sonexo/releases/tag/v1.1.2) · [Source revision](https://github.com/sr3m/sonexo/commit/762714e773fdcdf6a1ff40da3e62d2d9277684bd)

Use **Back** to return one menu level. Open [Cast screen](https://github.com/sr3m/sonexo/wiki/Playback#sonexo-on-tv) from **More options → View** or the player. The desktop layout switch appears only on phones and tablets.

### Sonexo 1.1.1 · Playback, affinity and galaxy previews

[Release notes](https://github.com/sr3m/sonexo/releases/tag/v1.1.1) · [Source revision](https://github.com/sr3m/sonexo/commit/e2d9137b68b145c28cf9072074be4820e4840910)

Resume a Spotify embed at the paused position. If autoplay is blocked in YouTube PiP, press **Play** in the video. See [playback controls](https://github.com/sr3m/sonexo/wiki/Playback#pausing-and-changing-tabs). Affinity Loop can choose a different artist in My Orbit. Shared galaxy links show the song title and a snapshot of its first orbit.

### Sonexo 1.1.0 · Search, My Orbit and playback

[v1.1.0](https://github.com/sr3m/sonexo/releases/tag/v1.1.0) · [Changelog](https://github.com/sr3m/sonexo/blob/main/CHANGELOG.md) · [Live build](https://www.sonexo.app/version.json)

**Search and discovery.** Sonexo builds fewer cards and reuses musical profiles. In a local test with 2,400 extra tracks, search took 58% less time and calculating moons for 20 songs took 73% less time. Compared results matched. See [Performance measurements](https://github.com/sr3m/sonexo/blob/main/docs/README.md#performance-measurements) for test conditions.

**My Orbit.** The galaxy reuses its background when changes are imperceptible. Opening **Next** keeps planets moving. Closing the view releases the previous scene. See [Camera and performance](https://github.com/sr3m/sonexo/wiki/Map).

**Playback.** Open **More options → Playback** to manage services, autoplay and continuous playback. The video starts in the player. Sonexo requests PiP when you leave or choose it. [Playback settings and album artwork](https://github.com/sr3m/sonexo/commit/cddb81d6e79c14c75218eaf9bb2250aa565e1406)

Paste a Spotify track link into Search. Full playback depends on account eligibility and authorization. For video behavior across Chrome, Edge and Firefox, see [pausing and changing tabs](https://github.com/sr3m/sonexo/wiki/Playback#pausing-and-changing-tabs).

### Playlists and a second screen

Paste a public or unlisted YouTube or YouTube Music playlist into **Search**. Choose **Import YouTube playlist**. Each unique recording becomes a planet. Moons are suggestions. Listen in order, try an affinity route or turn on Affinity Loop. The temporary view supports up to 100 videos. See [Playlists and galaxies](https://github.com/sr3m/sonexo/wiki/Playlists) and [implementation details](https://github.com/sr3m/sonexo/blob/main/docs/README.md#from-playlist-to-galaxy).

For HDMI or screen mirroring, choose **Enable TV view** in **Cast screen**. To control playback from a second device, open [sonexo.app/tv](https://www.sonexo.app/tv) on the TV and enter its ten-digit code on the controller. The map supports a direct connection and an encrypted fallback. See [Sonexo on TV](https://github.com/sr3m/sonexo/wiki/Playback#sonexo-on-tv) for full-interface mirroring.

## Frequently asked questions

- **Why is a song close to my Sun?** Personal activity and saves determine its rank. The song map measures similarity to a musical reference.
- **Why does a genre count grow?** Catalog requests finish at different times. Sonexo merges their results.
- **What does Google authorize?** Linking a profile and writing a private YouTube playlist require separate permissions.

## About this edition

The 1.2.0 release corresponds to [this revision](https://github.com/sr3m/sonexo/commit/46fcf5258c006e2e79e701e5cfc24b6560aca199). Examples and the code index retain historical source links. Compare [subsequent changes](https://github.com/sr3m/sonexo/compare/v1.2.0...main) if your interface differs.

[Music discovery apps](https://www.sonexo.app/en/music-discovery-apps) · [Find similar songs](https://www.sonexo.app/en/find-similar-songs) · [Similar artists](https://www.sonexo.app/en/similar-artists)
