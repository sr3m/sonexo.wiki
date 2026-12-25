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

For tags, the Dice coefficient is twice the overlap divided by the sum of set sizes. Two sets of three sharing two tags score 4/6. In harmony, C–G–Am–F and D–A–Bm–G preserve intervals after transposition even though their roots change.

Affinity is **100 times the weighted mean of comparable similarities**. Ranking uses an internal 0–24 scale and rounds only for display.

With only genre and tempo enabled, identical genres and a 15 BPM gap yield 100 × (90 + 60 × exp(−1)) / 150 ≈ **75%**. Missing tempo leaves 90/90 = **100%** based on one signal. Identical tempo and measured zero genre overlap yield 60/150 = **40%**. A dash means no comparable evidence.

## Understand a partial match

- **Genre and style** count equivalent spellings once. Pop and K-pop can receive partial credit if one recording has only a single genre. K-pop and J-pop share no credit solely because they have the same parent. Compare marks style inferred from a store category. It cannot provide a second vote when that genre already matches.
- **Rhythm** can recognize 86 and 172 BPM as two ways to count a pulse. If style, genre or harmony strongly supports the pairing, this gives 50% for tempo. A gap up to 6 BPM from exact doubling still counts as a tempo match. Direct tempos within 10 BPM always score higher.
- **Harmonic progression** can recognize a repeated cycle starting on a different step. The cycle comparison uses observed transitions and awards up to 90%. Chord order and section order keep their own scores.
- **Lyrics** count each distinct line once for vocabulary and adjacent word pairs. A theme needs two different words in each text. Similar line lengths and a single repeated word cannot establish a match alone.

## When the star appears

- **Direct link.** A positive score needs an active signal such as a shared tag, a gap of at most 10 BPM, sequence or progression ≥ 50%, or structure ≥ 60%. Genre weights of 70 or higher restrict metal crossovers.
- **Filled star.** The unrounded score must reach 50%, with two musical criteria and a foundation of style ≥ 40%, genre ≥ 50%, or sequence or progression ≥ 50%. Style and instruments count together. Year and performer alone are insufficient.
- **Track evidence.** When tempo, lyrics or composition are active, Sonexo also checks for enabled evidence such as a gap ≤ 10 BPM, shared profile, lyric themes ≥ 25%, sequence or progression ≥ 50%, or structure ≥ 80%.
- **Catalog estimate.** Distinct external releases lacking comparable instrumentation, tempo, chords, progression and structure can qualify with style and genre each ≥ 75% and total ≥ 80%. The card labels the estimate.
- **Outline.** In Songs, the best valid direct link can receive an outline when none qualifies for a filled star. With no valid candidate the star can disappear. Zooming out retains the first layer as the reference.

## Choose a different artist

Open **Adjust affinity** on the map or in [My Orbit](https://github.com/sr3m/sonexo/wiki/My-Orbit). On mobile, use **More options → Your music → Adjust affinity**. Turn on **Different artist** and apply the change. The switch is off by default.

Affinity Loop skips the current song’s main artist and picks the highest-scoring eligible connection. If the map has no suitable direct match, Sonexo checks the wider catalog. Each new song becomes the reference. For example, after Tame Impala → MGMT, a different Tame Impala song is eligible again. The filter leaves the affinity percentages unchanged.

## Refresh or keep listening

Direct recommendations vary primary artists and skip labeled intros, skits, interludes and outros. When the score and number of matching signals tie with little evidence, the song at the center breaks the tie. Reopening that song with the same data and settings gives the same result.

**Shuffle Affinity** refreshes recommendations around the same track. **Restore affinity** retrieves the previous selection. **Highest affinity** shows up to five alternatives measured from the same branch origin.

**Affinity Loop** selects the best eligible first-level connection. It excludes the reference, origin, scheduled tracks and failed attempts. The search may expand before accepting weaker evidence. Sonexo separates the pending candidate from the confirmed track and shares the choice across the queue, indicator and animation.

To avoid recommending the same recording, Sonexo normalizes the primary artist, title, guest credits and edition labels such as Live, Acoustic and Remastered. Manual search retains editions. Alternate titles can slip through, and arrangements with identical names can be grouped.

[Worked example](https://github.com/sr3m/sonexo/blob/main/docs/README.md#affinity) · [Playback and video](https://github.com/sr3m/sonexo/wiki/Playback)

### Source code

[affinity.js](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/src/core/affinity.js) · [versions.js](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/src/core/versions.js) · [shuffle-affinity.js](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/src/core/shuffle-affinity.js) · [next-in-loop.js](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/src/features/player/next-in-loop.js) · [affinity-loop.js](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/src/features/player/affinity-loop.js)

---

[Explore the catalog](https://github.com/sr3m/sonexo/wiki/Explore)  ←  **2 of 9**  →  [My Orbit](https://github.com/sr3m/sonexo/wiki/My-Orbit)
