[Home](https://github.com/sr3m/sonexo/wiki)  /  Playback and video  ·  [Open Sonexo](https://www.sonexo.app/)

## Listen to an imported playlist

**In order** keeps the first occurrence of each recording. The affinity route reorders those tracks. **Affinity Loop** can follow recommendations beyond the list. For YouTube, a manual choice takes priority over the imported video ID. If embedding is restricted, try **Change video**.

## Sonexo on TV

1. Connect both devices to the same Wi-Fi network and open [sonexo.app/tv](https://www.sonexo.app/tv) on the TV.
2. Open **Sonexo on TV** on the controller. Enter the ten digits and select **Link TV**.
3. Pairing displays a desktop song or album map and playback progress. Compatibility mode refreshes the map every few seconds over an encrypted channel.
4. For My Orbit, playlists or the entire interface, choose **Show entire tab** when the direct connection and browser support it. Select the current tab. Include tab audio and enable sound on the TV if needed.
5. Return to the TV map to stop capture or disconnect to end the session.

Compatibility mode carries map state only. Use system screen mirroring with a compatible receiver if the TV lacks a browser or capture is unavailable. See [second screen](https://github.com/sr3m/sonexo/blob/main/docs/README.md#second-screen).

## Choose a source

Select a track and press ▶. Check the edition when switching providers. A catalog result may have no playable audio in your region.

| Source | Playback | If it fails |
|---|---|---|
| iTunes | Store preview | Try another edition. |
| Apple Music | Authorize MusicKit in Your Music with an eligible subscription. | Opening Apple Music leaves the app. The embed has its own session. |
| Spotify | Full playback requires Web Playback SDK, Premium and an authorized account. | The official embed controls its own availability and duration. |
| YouTube | Embedded video matched by title and artist | Check the channel and edition under Change video. |
| SoundCloud | Official track widget | Press play inside the widget. Rights and territory may limit playback. |

### Pausing and changing tabs

- **Spotify.** Pausing stops the local progress timer. SDK position updates still apply. Resuming starts a single clock.
- **YouTube.** Keep the player docked or detach it within Sonexo. Picture-in-Picture (PiP) depends on browser support, provider policy and user interaction. If automatic entry fails, try the PiP control while playing. A separate browser window has different behavior from always-on-top PiP.
- **Chrome and Edge.** Builds with continuous playback under **More options → Your Music** can keep the same video window across tabs. Start playback if paused. Returning to the player or closing the window restores the embedded view. An optional automatic mini-window in builds that offer it requires pop-up permission. Manual pauses take priority.
- **Stuck at 0:00.** If the viewer responds but YouTube stalls for 14 seconds, the fallback can close the window and recover the visible player. If playback never started, the original position and volume are retained.
- **Firefox.** Try the browser's PiP control during playback. Automatic opening and resumption depend on browser and provider. See [YouTube playback](https://github.com/sr3m/sonexo/blob/main/docs/README.md#youtube-and-tab-changes) and the [changelog](https://github.com/sr3m/sonexo/blob/main/CHANGELOG.md).
- **TV.** Separate camera messages stop during full-tab capture and while the page is hidden. Returning to a visible paired map resumes synchronization.

### Video, artwork and lyrics

On desktop the docked video sits at the left of the bar. Detach it and drag the handle to move it. Docking reuses the viewer. Mobile layout depends on available space. Selecting a cover can leave the current video playing.

Open **Lyrics** and resize the reader alongside the video. For mismatched live versions check the album and title. Instrumentals, missing matches and temporary provider errors have different causes. If software volume has no effect, use the phone buttons. Tap the viewer if autoplay is blocked.

## YouTube on iPhone and iPad

1. Start the video and open **Picture-in-Picture → Full screen**. The viewer may reload at the current second and need another tap.
2. Use system PiP if available. The browser, video and account determine support. A tab change can pause the embed until you return.
3. If the control is missing, continue in YouTube at the current position. Background music depends on the service and plan.
4. Close full screen and return to embedded video from the PiP menu.

## Change the next suggestion

Choose **Adjust affinity → Different artist** and apply the change to skip the current artist on each automatic transition. Open **Up next** to check the new pick. A song you queued manually still plays first. Automatic selection resumes from that song. If no eligible match remains, the loop ends. You can relax the filter and restart it.

[Affinity settings](https://github.com/sr3m/sonexo/wiki/Affinity) · [My Orbit](https://github.com/sr3m/sonexo/wiki/My-Orbit)

## Affinity Loop transitions

With compatible previews and data saver off, Sonexo prepares the next track six seconds from the end. The final three seconds use an equal-power crossfade once the next output starts. Cover motion follows playback when pausing or seeking.

Devices that restrict software volume or simultaneous outputs reuse one output and may pause briefly. Apple Music, Spotify and YouTube switch sequentially. Loop may try another candidate after a failure.

[Affinity and Loop](https://github.com/sr3m/sonexo/wiki/Affinity) · [Playlists and galaxies](https://github.com/sr3m/sonexo/wiki/Playlists)

### Source code

[floating-video.js](https://github.com/sr3m/sonexo/blob/9c2d868df1ca43be700e64600ec4fbf0b1baab17/src/features/player/floating-video.js) · [picture-in-picture.js](https://github.com/sr3m/sonexo/blob/d5ba631d8892e4e5a6ba48ede8ce9ff44cbc1da8/src/features/player/picture-in-picture.js) · [lyric-reader.js](https://github.com/sr3m/sonexo/blob/9c2d868df1ca43be700e64600ec4fbf0b1baab17/src/features/player/lyric-reader.js) · [audio-session.js](https://github.com/sr3m/sonexo/blob/9c2d868df1ca43be700e64600ec4fbf0b1baab17/src/features/player/audio-session.js) · [youtube-playback.js](https://github.com/sr3m/sonexo/blob/d5ba631d8892e4e5a6ba48ede8ce9ff44cbc1da8/src/services/youtube-playback.js)

---

[Accounts and sync](https://github.com/sr3m/sonexo/wiki/Accounts)  ←  **5 of 9**  →  [Playlists and galaxies](https://github.com/sr3m/sonexo/wiki/Playlists)
