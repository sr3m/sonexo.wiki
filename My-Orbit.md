[Home](https://github.com/sr3m/sonexo/wiki)  /  My Orbit  ·  [Open Sonexo](https://www.sonexo.app/)

**My library → Saved songs** includes both liked and bookmarked songs. A song with both marks appears once and stays until you remove both. Frequent plays alone only qualify a song for My Orbit.

## My Orbit in CarPlay

With an [authorized CarPlay build](https://github.com/sr3m/sonexo/wiki/Playback#carplay) and the matching web update, the **My Orbit** tab shows up to 40 songs in personal ranking order. The Sun and planets appear as still thumbnails. For songs without a public YouTube Music link, Sonexo asks before sending the artist and title to search. Visiting a shared orbit leaves your ranking intact. To keep a local copy between launches, choose **More options → CarPlay → Remember on this iPhone** while parked. Turn the option off to delete that copy.

## Whose orbit is it?

In **My Orbit**, you are the Sun. Each planet follows its own orbit around you. The name refers to the path **you** travel with your entire system through the musical universe of Sonexo.

Save a song you discover and it becomes a **planet**. Related songs can appear as **moons**. Save a moon and it becomes a planet in its own right. Songs you return to often can move closer to the Sun. Over time the system reflects your changing tastes.

> *Your gravity. Your journey. Your music.*

## Share and visit an orbit

1. Open **My Orbit** and choose the tab your friend should see first. Select the share icon beside the list. Check the public name and preview, then choose **Copy link** or **Share link**. The link card shows a title such as **Luna's Orbit** and a snapshot of your Sun and up to twelve visible planets against a starry nebula. In Songs, each planet also shows its nearby moons. A gold rim marks the closest match. Clear the name to share as **Guest**.
2. Your friend can open the link without signing in. Paste a Sonexo link into search and choose **Open here** to visit in the same tab. A compatible installed app can reuse its window when another app sends it a link. Your current orbit fades toward the lower left. A spacecraft appears in the center and accelerates toward the new Sun. The stars streak past, then separate on approach to your galaxy. The destination Sun comes into view as points of light resolve into album covers.
3. Select a planet or open the Songs or Albums list. Use the bookmark to save one item to your own library. Guests keep bookmarks in their browser.
4. Choose **Back to My Orbit** to watch the planets spiral into a black hole. The Sun’s light bends into a ring. Follow smooth arcs of blue light as they turn gold around your own Sun and your covers come into focus. Select **Skip** during either flight for an immediate arrival. Reduced motion skips both flights automatically.

Anyone with the link can visit this snapshot. It contains ranked songs, including frequently played tracks, and saved albums. The name you choose is public. The rest of your profile and your search and play counts stay private. Suggestions may vary. Sharing while visiting forwards the original link. Changes to your library leave existing links intact. Share again to send a new snapshot.

## My Orbit and imported galaxies

In My Orbit your personal score influences distance. In an [imported playlist](https://github.com/sr3m/sonexo/wiki/Playlists), the Sun reads **Playlist** and planets start with equal weight. Favorites stay separate. Use the heart to save one track independently.

My Orbit and flights follow the browser’s refresh rate and can exceed 60 fps on compatible displays, even during video playback. During automatic rotation, Sonexo increases curve precision and smooths the orbit guides when the device can sustain the extra detail. If drawing slows down, it lowers detail in steps while keeping the planets on their paths. On mobile, depth blur stays off until the rotating scene sustains 60 fps. Data saver limits automatic rotation to 30 fps and keeps blur off.

With motion enabled, the Sun’s rays start moving when you enter My Orbit and keep moving when you pause the music. Golden pulses travel from the Sun to your planets, including in lightweight mode. Moons orbit their own planet. The camera prioritizes nearby systems to limit drawing work. Pan to explore another region. In both views, the affinity route visits the main tracks and Affinity Loop can move to moons. Only the personal view participates in orbit restoration on reload.

The Sun keeps moving as you zoom out to **Discover** and open a planet. Tilt the galaxy in 3D to see the dust follow the curved orbits above and below the Sun. Its center follows your pan. As you tilt the view, Sonexo reuses the shape of the spiral and projects it from the new angle. With motion enabled, faint clouds of dust drift slowly in front of and behind the planets. Open a song to see the clouds pass between its moons. You can still tap the covers through the dust. Distant stars twinkle and a shooting star passes every 6.5 seconds, even in **Discover**. Turn your device or resize the window to see the moons follow the new shape of their orbits. When you return from another app or the offline catalog, the Sun and the moons resume from where they paused.

## Build your personal map

Select the gold person with an orbit beside the 3D cube on desktop or the three-dot menu on mobile. As the spacecraft takes off, a halo expands smoothly across the stars and fades as you approach your Sun. Tap the Sun to recenter. Close My Orbit to return through a black hole to the same map and zoom. Choose **Skip** or press Escape during either trip to arrive immediately. Reduced motion skips both trips. Exploring a song opens its map directly.

1. Search for a song. Hover over the musical note on desktop or tap the visible heart on mobile. You can also like a song on its cover.
2. Liked or saved tracks enter immediately. For signed-in listeners, other tracks enter when the 21st counted play starts. Search selections affect ranking but cannot add a track on their own. Pausing and resuming count as one play.
3. Switch between Songs, Albums, Artists and Genres without clearing the queue. Saving an album adds the album without liking all its tracks.
4. Zoom out or choose **Discover**. Most moons become points of light, then disappear as you move farther away. Larger collections hide moons sooner. Distant planets remain selectable as dots, with likes in pink. Zoom in, hover over a planet or focus it with the keyboard to reveal its moons. The current and next songs keep their controls.
5. Open a song planet and hover over a moon. Choose **Play** beside the heart to hear that moon’s song without leaving the system. The same button changes to **Pause** during playback. With the keyboard, tab from the moon’s cover to **Play** and press Enter or Space.

## Genre symbols

Select **Genres** to find the same icons as on the main map. The planet, the list and the shared image use the genre drawing. The individual songs keep their covers. Zoom in when distant planets appear as dots.

My Orbit follows the [same genre rules as the map](https://github.com/sr3m/sonexo/wiki/Explore#recognize-a-genre). A saved song can appear in both a subgenre and its family. Other influences can affect which songs Sonexo recommends nearby.

## Artist portraits

Artists shows profile photos on planets, recommendations and list rows, including imported playlists. Songs and Albums restore cover art. Initials indicate a missing picture or ambiguous joint credit. Photos have no effect on scores or position. See [artist photos](https://github.com/sr3m/sonexo/wiki/Explore#artist-photos).

## Why positions change

**Points = base + 2 × log₂(1 + plays) + log₂(1 + search selections)**

The base is 6 for a like, 3 for a save alone and 0 otherwise. A liked and saved song gets 6 base points. Each additional repeat contributes a little less.

| Example | Base | Plays | Selections | Points |
|---|---:|---:|---:|---:|
| New favorite | 6 | 0 | 0 | 6 |
| Saved and played | 3 | 3 | 1 | 8 |
| Saved after searches | 3 | 0 | 3 | 5 |
| Frequent favorite | 6 | 7 | 3 | 14 |

Higher scores occupy inner orbits. Removing a like can leave a saved or frequently played song visible.

## Adjust Affinity Loop in My Orbit

Open **Adjust affinity** in the toolbar or under **More options → Your music** on mobile. Choose a preset, edit the eight weights or set the song language. With **Different artist** on, Affinity Loop picks the closest eligible planet or moon. An artist can return after you’ve heard ten other distinct main artists. Saved planets stay visible. Turn the filter off to follow the usual connections again.

Press **Apply** to update the next suggestion while the current track keeps playing. My Orbit and the map share these [affinity settings](https://github.com/sr3m/sonexo/wiki/Affinity). Use **∞** to start or stop Affinity Loop.

## Choose a listening order

The opening draw considers the collection and avoids the previous opener when alternatives exist. **By affinity** favors higher personal scores. **Affinity path** draws each subsequent song from the three strongest positive musical connections still pending. With no eligible links, it draws from the three highest remaining personal scores. Both modes stay within your planets.

The path weights each score by its square. Scores of 3, 2 and 1 give probabilities of 9/14, 4/14 and 1/14. Two runs through the same library can start differently.

In **My Orbit → Share My Orbit**, choose **YouTube Queue** to open up to 100 unique videos in orbit order. For larger orbits, choose **Top 100 by plays** or **100 at random**. Sonexo skips unavailable matches and duplicates, filling gaps from the same orbit. Preparing a queue does not publish an orbit link or save a playlist.

## Manage activity

In **My profile → My Orbit activity**, clear counts while keeping likes. Tracks that qualified only through activity can disappear. Manage saves separately. Orbit events keep per-recording counts and omit query text and playback times. External searches may send terms to the catalog provider.

[Accounts and sync](https://github.com/sr3m/sonexo/wiki/Accounts) · [Camera and performance](https://github.com/sr3m/sonexo/wiki/Map)

### Source code

[orbit.js](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/src/core/orbit.js) · [orbit.js](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/src/features/account/orbit.js) · [orbit-surface.js](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/src/features/motion/orbit-surface.js)

---

[Affinity and Loop](https://github.com/sr3m/sonexo/wiki/Affinity)  ←  **3 of 9**  →  [Accounts and sync](https://github.com/sr3m/sonexo/wiki/Accounts)
