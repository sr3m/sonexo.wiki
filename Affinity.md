[Home](https://github.com/sr3m/sonexo/wiki)  /  Affinity and Loop  ·  [Open Sonexo](https://www.sonexo.app/)

## Read the network

Each link compares its endpoints. In A → B → C, the percentage beside C compares B with C. Open **Compare** to measure A against C directly. Perspective, zoom and available space also affect the apparent distance.

## Reproduce a score

Open **Adjust affinity** and choose a preset or set each weight from 0 to 100. Zero disables a criterion. The language filter limits eligible tracks. Keep the same edition, weights, filters and available data when reproducing a score.

| Criterion | Default | Signal |
|---|---:|---|
| Style and instruments | 95 | Track features and style tags, excluding tags already counted as genres |
| Genre | 90 | Shared genres and aliases, with partial credit for a direct parent and child |
| Rhythm and tempo | 60 | exp(−ΔBPM/15), with partial credit for a supported double pulse on songs. Albums use the rounded median of at least four tempos. |
| Lyrics | 20 | Comparable text or editorial themes |
| Era | 8 | max(0, 1 − absolute year gap / 24) |
| Chord sequence | 30 | Ordered roots and chord qualities |
| Harmonic progression | 75 | Intervals and chord qualities across transitions |
| Structure | 18 | Order and repetition of sections |

For songs, **Style and instruments** gives track profiles 70% and album tags 30% when both are available. Sonexo learns which traits occur together in the bundled catalog. For example, *Kids* by MGMT and *Poker Face* share dance and retro synths. A closer tempo alone can lose to that combination. **Compare** lists observed matches and explains when related traits also affect the score.

Distinctive album tags and lyric themes carry more weight than frequent ones. When neither song has a profile, general instruments and genre names alone contribute at most 65% of the style base. A broad genre also carries less weight when the listing includes a more specific one. A shared tropical category gives salsa and merengue less credit than two salsa tracks receive. Search results and listening history never retrain these models.

In harmony, C–G–Am–F and D–A–Bm–G preserve intervals after transposition even though their roots change.

Affinity is **100 times the weighted mean of comparable similarities**. Ranking uses an internal 0–24 scale and rounds only for display.

With only genre and tempo enabled, identical genres and a 15 BPM gap yield 100 × (90 + 60 × exp(−1)) / 150 ≈ **75%**. Missing tempo leaves 90/90 = **100%** based on one signal. Identical tempo and measured zero genre overlap yield 60/150 = **40%**. A dash means no comparable evidence.

### Try the model

Open [Blinding Lights](https://www.sonexo.app/#ejemplo=blinding-lights) and choose **Compare**. With the bundled editions and default settings, **Physical** scores 40% and **Save Your Tears** scores 53%. Read the genre row in the first comparison and the style row in the second. Both comparisons use eight criteria. Another edition, edited lyrics or different weights can change the result.

To isolate one weight, try the [worked example](https://github.com/sr3m/sonexo/blob/v1.2.0/docs/README.md#a-worked-comparison). The [evaluation](https://github.com/sr3m/sonexo/blob/v1.2.0/docs/README.md#song-similarity-models) shows how often a recommendation recovers a hidden catalog label. That is a different question from whether a listener likes the result.

## Understand a partial match

- **Genre and style** count equivalent spellings once. Pop and K-pop can receive partial credit if one recording has only a single genre. K-pop and J-pop share no credit solely because they have the same parent. Compare marks style inferred from a store category. It cannot provide a second vote when that genre already matches.
- **Rhythm** can recognize 86 and 172 BPM as two ways to count a pulse. If style, genre or harmony strongly supports the pairing, this gives 50% for tempo. A gap up to 6 BPM from exact doubling still counts as a tempo match. Direct tempos within 10 BPM always score higher.
- **Harmonic progression** can recognize a repeated cycle starting on a different step. The cycle comparison uses observed transitions and awards up to 90%. Chord order and section order keep their own scores.
- **Lyrics** count each distinct line once for vocabulary and adjacent word pairs. A theme needs two different words in each text. Similar line lengths and a single repeated word cannot establish a match alone.

## When the star appears

The star shows the first match from the local catalog while Sonexo checks lyrics and additional recommendations. Once those checks finish, the star moves only if another song wins. You can open **Best match** while you wait. The panel updates with the map and keeps a comparison you selected open, even if the track drops out of the first five alternatives. A song queued by hand stays next.

The live map on iPhone and iPad works the same way. Opening a native sheet pauses the visual update. If you choose another center, late results from the previous song cannot move the new star. [How the update works](https://github.com/sr3m/sonexo/blob/main/docs/README.md#keeping-the-first-match-visible)

In **Songs**, the star marks the highest-scoring valid connection to the center. Sonexo compares scores before rounding, favors stronger evidence on exact ties and otherwise keeps map order. The star stays on the first layer as you zoom out. Without a valid direct connection, there is no star.

- **Direct link.** A positive score needs an active signal such as a shared tag, a gap of at most 10 BPM, sequence or progression ≥ 50%, or structure ≥ 60%. Genre weights of 70 or higher restrict metal crossovers.
- **Filled star.** The unrounded score must reach 50%, with two musical criteria and a foundation of style ≥ 40%, genre ≥ 50%, or sequence or progression ≥ 50%. Style and instruments count together. Year and performer alone are insufficient.
- **Track evidence.** When tempo, lyrics or composition are active, Sonexo also checks for enabled evidence such as a gap ≤ 10 BPM, shared profile, lyric themes ≥ 25%, sequence or progression ≥ 50%, or structure ≥ 80%.
- **Catalog estimate.** Distinct external releases lacking comparable instrumentation, tempo, chords, progression and structure can qualify with style and genre each ≥ 75% and total ≥ 80%. The card labels the estimate.
- **Outline.** The winner has limited evidence. A stronger match keeps the star even when another track has more supporting evidence. When data is incomplete, the detail panel shows how many active criteria could be compared.

## Choose a different artist

Sonexo checks each song's artist credit, so one compilation can supply several different artists. If the map has empty slots, Sonexo checks the genre directory and scores candidates with your current settings. An empty subgenre such as Romantic bachata can lead to a search for Bachata. Language and artist filters still apply, so some maps will have fewer than eight recommendations.

Open **Adjust affinity** on the map or in [My Orbit](https://github.com/sr3m/sonexo/wiki/My-Orbit). On mobile, use **More options → Your music → Adjust affinity**. Turn on **Different artist** and apply the change. The switch is off by default.

After Tame Impala plays, Sonexo waits for **ten other distinct main artists** before recommending Tame Impala again. Two MGMT tracks count as one artist. If you queue Tame Impala manually, the wait starts over when the song plays. Browsing, preloading and failed attempts don’t count.

New song maps and **Shuffle Affinity** skip recent artists and recommend at most one song per main artist. **Origin** lets you go back manually. The filter leaves affinity percentages unchanged. If the map has no eligible direct match, Affinity Loop checks the wider catalog. If none qualifies, the loop stops and suggests adjusting the filter.

## Refresh or keep listening

Direct recommendations vary primary artists and skip labeled intros, skits, interludes and outros. When the score and number of matching signals tie with little evidence, the song at the center breaks the tie. Reopening that song with the same data and settings gives the same result.

**Shuffle Affinity** refreshes recommendations around the same track. **Restore affinity** retrieves the previous selection. **Best match** shows up to five alternatives measured from the same branch origin.

**Affinity Loop** checks the direct connections once and chooses the highest-scoring track allowed by your language and artist settings. It skips the center, the song you came from, recent listens, scheduled tracks and failed attempts. Loop checks the wider catalog only when no visible track qualifies for playback.

Open **Best match** before starting Loop to preview the next eligible direct connection without queuing it. Loop plays the starred song if it qualifies. Otherwise, the panel explains why it was skipped and shows the alternative. If no direct match qualifies, the panel tells you Loop will search the catalog. Switching Loop on or off leaves the star and its percentage unchanged, even when the next song comes from that search.

To avoid recommending the same recording, Sonexo normalizes the primary artist, title, guest credits and edition labels such as Live, Acoustic and Remastered. Manual search retains editions. Alternate titles can slip through, and arrangements with identical names can be grouped.

[Worked example](https://github.com/sr3m/sonexo/blob/main/docs/README.md#affinity) · [Playback and video](https://github.com/sr3m/sonexo/wiki/Playback)

### Source code

[affinity.js](https://github.com/sr3m/sonexo/blob/main/src/core/affinity.js) · [versions.js](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/src/core/versions.js) · [shuffle-affinity.js](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/src/core/shuffle-affinity.js) · [next-in-loop.js](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/src/features/player/next-in-loop.js) · [affinity-loop.js](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/src/features/player/affinity-loop.js)

---

[Explore the catalog](https://github.com/sr3m/sonexo/wiki/Explore)  ←  **2 of 9**  →  [My Orbit](https://github.com/sr3m/sonexo/wiki/My-Orbit)
