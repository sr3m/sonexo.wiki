[Home](https://github.com/sr3m/sonexo/wiki)  /  Camera and performance  ·  [Open Sonexo](https://www.sonexo.app/)

## Explore a playlist galaxy

The **Playlist** Sun marks a temporary list. Each planet represents a recording. Use **Discover** or zoom out to see more of the map. Zoom in to inspect moons. Sonexo computes nearby systems first and retains visible moons as the catalog grows. Sparse data or language filters may leave a planet without satellites.

In large playlists and [My Orbit](https://github.com/sr3m/sonexo/wiki/My-Orbit), the overview hides most moons and simplifies distant planets to dots. During a drag or pinch, Sonexo draws those dots together. When you release, each planet has its own keyboard control again. Zooming in restores covers and moons in batches without changing the queue.

A paired TV shows the desktop map of the selected song or album. For the full orbit use [tab capture or system mirroring](https://github.com/sr3m/sonexo/wiki/Playback#sonexo-on-tv).

## Read the genre map

In **Genres**, each drawing identifies a style. The label under the name explains its relationship to the center. For example, the palm tree marks Tropical music whether you reach it from Latin music or Bachata. Switch between 2D and 3D or zoom out to compare nearby styles.

Select **Related genre** to explore a different list. For example, Disco and R&B are connected, but a disco influence alone does not put a pop song in R&B. See [how Sonexo assigns genres](https://github.com/sr3m/sonexo/wiki/Explore#recognize-a-genre).

## Music maps in CarPlay

In the [CarPlay build](https://github.com/sr3m/sonexo/wiki/Playback#carplay), choose **Maps → Song connections**. Each of the 12 included maps starts with one song and eight neighbors ranked by Sonexo. A highlighted point shows the track's position. You can also browse albums, artists and genres. With the matching web update, **iPhone map** opens songs from the current selection. Choose a song to open it in YouTube Music or start a Sonexo queue. The animated map and camera controls stay on the phone.

## Move around the map

Zoom out to reveal more songs. In smaller catalogs, Sonexo spreads tracks across layers so the same recording never appears twice in view. If a branch runs out, Sonexo waits for pending results and tries other artists without changing your affinity settings.

The first visit starts in **3D** with rotation enabled. Switch off rotation to pan. Switching to 2D and back preserves that preference. On phones see **More → View** for controls that do not fit in the header.

If a screen rotation, app switch or native sheet interrupts a drag or pinch, the map releases the gesture. You can start a new one as soon as you return. This also works in My Orbit.

| Action | Result |
|---|---|
| Tap a neighbor twice | Inspect its card, then recenter without changing scale. |
| Drag with the left mouse button | Rotate in 3D when rotation is enabled. |
| Hold Ctrl or Command (⌘) and drag | Pan the map or My Orbit without changing the rotation setting. |
| Drag one finger | Rotate in 3D or pan in drag mode after a 6 px threshold. |
| Pinch | Finger distance sets scale and the midpoint moves the camera. A 0.12 radian dead zone filters small rotations. |
| Open a branch and go back | History arrows restore each saved view. |
| Recenter | Reset framing or tap the Sun in My Orbit. |

Direct links start at the center. Secondary lines connect branches. In **Songs**, the gold star marks the [highest-scoring direct match](https://github.com/sr3m/sonexo/wiki/Affinity#when-the-star-appears). Check **Up next** to see what Affinity Loop will play, especially if you already heard the starred track.

If fewer than eight songs match, the map checks the bundled charts and can look up more songs in the same genre. The first results appear immediately. More covers may appear as the lookup finishes. Zoom out to see additional branches.

Phones show up to six or eight direct matches when space allows. If a video leaves room for only two or four, open **Best match** to see up to five more choices from the same selection.

Turn on [Different artist](https://github.com/sr3m/sonexo/wiki/Affinity#choose-a-different-artist) to explore more artists. New song maps and **Shuffle Affinity** skip the last ten distinct main artists you heard and suggest at most one track per artist. You may see fewer covers in a small catalog. **Origin** still lets you return to the previous song. When browsing without playback, the map also skips the ten most recent distinct artists you centered. Visits leave your listening history unchanged.

## Customize the map

Open **More options → Customization** below your profile. Pick a **Theme** to change the sky, connections and controls. Gold still marks the best match.

| Theme | Colors |
|---|---|
| Classic | Sonexo red or Spotify green |
| Neon | Cyan and violet |
| Carina | Orange connections over the blue sky and dust ridges photographed by Webb |
| Trifid | Pink connections over a Hubble photograph tinted blue, violet and pink |

Each theme adds small accents of color to the dust clouds at the edges of the map. The center stays dark. With motion enabled, soft clouds of dust drift slowly between the covers. The closest wisps fade in and out as they pass in front of the artwork. Distant stars twinkle at different times and a faint shooting star passes behind the covers every 6.5 seconds. The Carina and Trifid photos stay still while the map turns. Tall screens use a separate portrait crop. Open **Customization** for [image credits](https://github.com/sr3m/sonexo#license-and-attribution) and links to the original photographs.

Under **Covers**, choose **Circle** for round covers or **Square** for squares with rounded corners. Both shapes work with every theme. Changes take effect immediately and leave playback and affinity weights intact.

## Mobile and home screen

The bottom bar groups Albums, Songs, Genres and Artists with a separate search button. Search adjusts to the keyboard. On iPhone, choose **Share → Add to Home Screen** in Safari. Check bottom spacing in Safari and standalone mode.

Video starts in the artwork slot. Expanding it adds a row in portrait or a side column in landscape when space allows. Keep the active track accessible when minimizing. Larger screens allow a movable detached viewer. See [Playback and video](https://github.com/sr3m/sonexo/wiki/Playback).

## Motion during a song

After five idle seconds, enabled motion can start. For known durations, p is elapsed time divided by duration, clamped to [0, 1]. Expansion follows **(1 − cos(2πp)) / 2**.

| Progress | 0% | 25% | 50% | 75% | 100% |
|---|---:|---:|---:|---:|---:|
| Expansion | 0 | 0.5 | 1 | 0.5 | 0 |

The camera moves out until halfway and returns by the end. Expansion measures phase, independent of the displayed zoom. Tempo scales orbital speed from 0.90× to 1.10×. Unknown durations skip phase calculation. Gestures restore manual control.

## Rendering and memory

- `requestAnimationFrame` batches camera events. Panning reuses curves. Fast pinches can transform the group until the final projection is ready.
- Beams reuse up to six elements on desktop, four on mobile and three on constrained devices or dense maps. Covers and links share coordinates.
- The 2D and 3D maps and their beams follow the browser’s refresh rate, including during video playback. They can exceed 60 fps on compatible displays. Data saver limits automatic camera motion to 30 fps.
- On phones and tablets, covers stay sharp until the rotating map sustains 60 fps. If the frame rate drops, Sonexo switches off blur on the covers, player, navigation and lyrics.
- The 3D guide follows a smooth curve between covers at different distances from the center, including where the ring closes.
- Adaptive resolution adjusts the rotating map in four steps. When the device has enough time between frames, Sonexo sharpens links and adds detail to 3D guides. The threshold starts at 50 fps and rises to 60 fps on faster devices. Song maps can reach native screen density up to 12 million canvas pixels and 6,144 pixels per side. Slower devices reduce detail first. Text, controls and covers keep their resolution.
- On large displays and devices that struggle to draw the map, the nebula and distant stars stay still while the planets and beams keep moving. The map also pauses its light animation during trips to and from My Orbit.
- On browsers that report interaction timing, a slow tap or keystroke during rotation lowers detail for a few seconds to keep controls responsive.
- Hidden tabs suspend animation. Playback follows provider rules. To investigate heat, compare the same map with reduced motion and video off.

Test one track in both orientations. Open lyrics, expand video and return to the bar. Check center visibility, link alignment and accidental touches during pinches.

### What changes as the sky turns

In 2D and 3D, Classic and Neon can reuse a sky image while star displacement stays below one pixel. Up to 1,650,000 canvas pixels, the sky can stay on its own transparent layer beneath the moving links. During rotation, links and beams share the same curve coordinates. Manual control restores the latest SVG paths. Switching between Classic and Neon recolors the dust without redrawing the stars. Carina and Trifid use the photograph as the sky. When you start with either photo, Sonexo waits until you choose Classic or Neon to draw the dense star field and load its two cloud textures.

My Orbit suspends cover interpolation behind it while audio and fades continue. On return the map catches up. Closing detaches six Sun textures so the browser can release moons and controls.

### December 16, 2026 measurements

Chromium simulated 390 × 844 at 2× density on [Blinding Lights](https://www.sonexo.app/#ejemplo=blinding-lights). Compare [the baseline](https://github.com/sr3m/sonexo/tree/e405bf0a8bd6d021885581c4b13945e89d2781a5) with [the optimized build](https://github.com/sr3m/sonexo/commit/f19cef6bfae5fdb5062761c5c927e2ca8b35331a).

| Observation | Before | After |
|---|---:|---:|
| Star draws in about 3.5 seconds | 101 | 13 |
| Map frames in that interval | 101 | 105 |
| Page listeners with My Orbit open | 1,665 | 711 |
| Page nodes after closing and garbage collection | 3,367 | 988 |

The memory test started at 978 nodes and opened and closed 20 songs with 234 visible moons three times. Measuring temperature or battery life requires physical phones.

[Sky renderer](https://github.com/sr3m/sonexo/blob/f19cef6bfae5fdb5062761c5c927e2ca8b35331a/src/features/motion/orbit-surface.js) · [Rendering tests](https://github.com/sr3m/sonexo/blob/f19cef6bfae5fdb5062761c5c927e2ca8b35331a/tests/render-budget.test.mjs)

### Source code

[idle-orbit.js](https://github.com/sr3m/sonexo/blob/9c2d868df1ca43be700e64600ec4fbf0b1baab17/src/features/motion/idle-orbit.js) · [motion.js](https://github.com/sr3m/sonexo/blob/9c2d868df1ca43be700e64600ec4fbf0b1baab17/src/features/motion/motion.js) · [explore3d.js](https://github.com/sr3m/sonexo/blob/9c2d868df1ca43be700e64600ec4fbf0b1baab17/src/features/explore3d/explore3d.js) · [header.css](https://github.com/sr3m/sonexo/blob/9c2d868df1ca43be700e64600ec4fbf0b1baab17/src/styles/header.css)

---

[Playlists and galaxies](https://github.com/sr3m/sonexo/wiki/Playlists)  ←  **7 of 9**  →  [Development and testing](https://github.com/sr3m/sonexo/wiki/Development)
