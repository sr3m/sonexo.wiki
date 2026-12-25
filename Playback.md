[Home](https://github.com/sr3m/sonexo/wiki)  /  Playback and video  ·  [Open Sonexo](https://www.sonexo.app/)

## Mobile player

On phones, Explore and Like sit just to the left of Play when available. The mobile bar hides Volume and Close. The YouTube tile keeps its sound control. On desktop, Like, Volume and Close stay together on the right. The YouTube tile has equal top, bottom and left margins. On phones and desktops, **Lyrics** sits beside Affinity Loop and **Share** stays beside **Save**. **Up next** appears beside Affinity Loop only while the loop is active. **More (⋯)** groups album details and casting. On phones it also includes available video and service links. Tap outside the menu or press Escape to dismiss it.

## Share from the player

On larger web screens, **Share** opens a menu above the button. Check the song and artist, then copy the link, prepare a YouTube queue or choose **Social image or video**. **View my galaxies** opens your library. Press Escape, click outside or click **Share** again to close the menu.

To name and save the map, select the bookmark beside **Share** and choose **Save galaxy**. For a map you already saved, choose **Update galaxy**.

## Normalize volume

Open **Playback → Normalize volume**. On mobile, open **More options** first. The in-app guide under **How Sonexo works → Normalize volume** explains what to do if one song sounds louder than the rest. **Normal** is on by default. Choose **Quiet** for a lower level, **Loud** for a higher one, or **Off** to use the original level.

- **Live measurement** appears when Sonexo can measure a streaming preview on your device. The targets are −18, −14 and −11 LUFS. The actual level can be lower to protect peaks.
- **Estimated level** appears when a service only provides volume controls. While a track is playing, use **−** or **+** next to **This track** to adjust it by 1 dB. After three different tracks on the same service, Sonexo uses the median of recent corrections for other tracks there. The regular volume slider and the phone buttons do not train the estimate.
- If the service or device controls the volume, use its own controls. Apps opened outside Sonexo manage their own levels.

Corrections stay in this browser or app on this device. **Clear learned levels** removes those corrections. Sonexo never needs microphone access for this feature.

## CarPlay

The [CarPlay build](https://github.com/sr3m/sonexo/wiki/Development#carplay-development) requires Apple approval for the iPhone app. Open **Sonexo** on the car display and choose a song from **Maps**, **My Orbit** or **Player → From iPhone**. CarPlay asks where to open it. Change the default in **Player → Open with** or **More options → CarPlay** on iPhone.

In **Maps → Genres**, the 14 included styles use distinct CarPlay symbols. Look for the guitar next to Bachata or headphones next to R&B. CarPlay uses the device's symbol library and keeps the song count under the title. The offline lists group individual songs, so a mixed album can contribute different tracks to Bachata and Merengue.

**Open in YouTube Music** tries to open that song in the [official app](https://support.google.com/youtubemusic/answer/9231765?co=GENIE.Platform%3DiOS&hl=en). Install it and sign in with Premium before driving. YouTube Music controls playback and may require another tap. If Sonexo lacks an exact link, choose **Search YouTube Music** to send the artist and title. If CarPlay cannot open the link, you can cancel or play in Sonexo.

**Play in Sonexo** starts a MusicKit queue. While parked, allow Music access in **More options → CarPlay** on iPhone. Sonexo checks for playable downloads in Music first. Streaming requires an Apple Music subscription and internet access. Now Playing provides playback controls and **Queue**. **From iPhone** lists upcoming selections supplied by the matching web version. Selecting a track starts it from the beginning. Spotify sessions and YouTube videos stay on the phone.

## External playback controls

Use **Previous** and **Next** on supported Now Playing screens to move through the Sonexo queue. With Affinity Loop on, Next follows the same suggestions as the in-app player.

For embedded YouTube playback on iPhone and iPad, rebuild and install the [iOS app](https://github.com/sr3m/sonexo/tree/db3b8d32aa4950ec23b7eb088f0e618bfa05e3fe/ios) from this release. The system and provider decide which controls appear. Apps opened outside Sonexo manage their own playback.

To check CarPlay or the lock screen, start in the middle of a three-song queue. Press Next once and then Previous. The player should return to the original song. If only ten-second jumps appear, check that playback is still inside Sonexo and that you installed the rebuilt iOS app.

## Listen to an imported playlist

**In order** keeps the first occurrence of each recording. The affinity route reorders those tracks. **Affinity Loop** can follow recommendations beyond the list. For YouTube, a manual choice takes priority over the imported video ID. If embedding is restricted, try **Change video**.

## Sonexo on TV

For HDMI or screen mirroring, open **More options → View → Cast screen → Enable TV view** on your computer. This enlarges titles, widens the docked video to 16:9 and leaves more room for the map. Use the arrow keys to move between controls and Enter to select. Choose **Exit TV view** in the same panel to switch back. Recognized smart TV browsers start in TV view automatically.

TV view follows the current tab. During idle playback the map controls hide. Move the pointer or press an arrow key to bring them back. To control the music from another device, pair by code.

1. Connect both devices to the same Wi-Fi network and open [sonexo.app/tv](https://www.sonexo.app/tv) on the TV.
2. On your phone or computer, choose **More options → View → Cast screen** or select **More (⋯) → Cast** in the player. Under **Sonexo on TV**, enter the ten digits and select **Pair TV**.
3. Pairing displays the map, artwork, title, artist and playback progress. Use the arrows on the TV remote to select full screen or disconnect, then press OK. Compatibility mode refreshes the map every few seconds over an encrypted channel.
4. For My Orbit, playlists or the entire interface, choose **Show entire tab** when the direct connection and browser support it. Select the current tab. Include tab audio and enable sound on the TV if needed.
5. Return to the TV map to stop capture or disconnect to end the session.

On a phone or tablet, turn the device sideways and choose **Enable desktop view** for a wider layout. Open **Cast screen** again and choose **Exit desktop view** to restore the original scale. Computers already use the desktop layout.

Compatibility mode carries map state only. Use system screen mirroring with a compatible receiver if the TV lacks a browser or capture is unavailable. See [second screen](https://github.com/sr3m/sonexo/blob/main/docs/README.md#second-screen).

## Choose a source

Select a track and press ▶. Check the edition when switching providers. A catalog result may have no playable audio in your region.

Open **More options → Playback** to manage services and YouTube preferences. **Change video** lists alternative recordings and lets you paste a YouTube link. If no clear match exists, Sonexo keeps the provider’s first result. A link you save takes priority. Open **External links and accounts** for provider sign-in and listening outside Sonexo. Your library stays in **More options → Saved**.

From **Change video**, select the **Back** arrow to return to Playback. Select it again to return to your position in More options. Choose **×** or press **Escape** to close the menu from any level.

| Source | Playback | If it fails |
|---|---|---|
| iTunes | Store preview | Try another edition. |
| Apple Music | Authorize MusicKit under More options → Playback with an eligible subscription. | Opening Apple Music leaves the app. The embed has its own session. |
| Spotify | Sign in with an authorized Premium account when available. | The official embed controls its own availability and duration. |
| YouTube | Embedded video matched by title and artist | Check the channel and edition under Change video. |
| SoundCloud | Official track widget | Press play inside the widget. Rights and territory may limit playback. |

### Sign in with Spotify

Spotify playback requires Premium and access to the registered app.

Open **More options → Playback → Spotify** or **My library → Music services**. If you see **Link to my profile**, authorize your Spotify Premium account. Sonexo returns to your selection. Press **Play** if your browser asks for a gesture. In a new tab or on another device, sign in to the same Sonexo profile and choose **Spotify** to use the saved connection.

**Stop using Spotify** releases the browser player and keeps the link. **Unlink** removes the saved connection from the profile. To revoke access at Spotify, visit [Connected apps](https://www.spotify.com/account/apps/). Your Sonexo sign-in stays separate from music playback.

When you see **Linking paused**, you can still choose **Sign in on Spotify**. That opens Spotify separately and leaves Sonexo unlinked. The Spotify card has its own session and controls how much of a track you can hear. Use the card to play, pause, resume and seek. The buttons below it control the Sonexo queue, Affinity Loop and other song actions.

If Sonexo cannot identify a song from its catalog or public chart reports, choose **Search on Spotify** and paste the track link. **Affinity Loop** skips unidentified tracks and continues on Spotify. If the browser requires another gesture, press **Play** on the new card.

### Pausing and changing tabs

Sonexo builds the local YouTube index at the first video lookup and reuses it for later songs. Affinity Loop, albums and ordered playlists prepare the next YouTube video ID at 40% progress or within 35 seconds of the end. Sonexo skips speculative requests when offline, hidden or saving data. When possible it switches tracks in the same visible player. A missed end event can be recovered when the player reports that the current video has ended.

Choose **Playback → External links and accounts → Open in YouTube Music** to open the current video with a time parameter or search for a song. The receiving app controls availability and seeking. Embeds can still pause for buffering, ads, autoplay restrictions or a hidden player.

- **Spotify.** Pausing stops the local progress timer. SDK position updates still apply. Resuming starts a single clock.
- **YouTube.** Pressing Play keeps the video in the player. **YouTube autoplay** and **Continuous playback** start enabled where supported. Sonexo remembers when you turn either setting off.
- **Automatic Picture-in-Picture (PiP).** With continuous playback enabled, switching tabs or minimizing while the video is playing requests PiP. If the browser allows it, playback starts at the current position. Returning to Sonexo brings the video back into the player. A manual pause stays in effect.
- **Manual PiP.** Select **Picture-in-Picture** while listening to keep the video separate across tab changes. Select **Return to player** or close PiP to bring it back. Sonexo never opens a pop-up as a fallback.
- **Chrome and Edge.** The browser can block automatic PiP or sound on any switch. YouTube plays in an iframe, which limits [automatic PiP in Chrome](https://developer.chrome.com/blog/automatic-picture-in-picture-media-playback). A new player may briefly interrupt playback. If autoplay is blocked in an open PiP window, press **▶** in the YouTube video to continue. Returning to the tab before the video starts restores the original position. If the viewer stalls for 14 seconds without a block, Sonexo closes PiP and restores the inline player when visible.
- **Firefox.** Use the [native PiP control](https://support.mozilla.org/kb/about-picture-picture-firefox) on the video, or enable automatic PiP on tab changes in Firefox settings if available. The browser manages those controls.
- **TV.** Separate camera messages stop during full-tab capture and while the page is hidden. Returning to a visible paired map resumes synchronization.

### Video, artwork and lyrics

On desktop, the video sits on the left of the player. Detach it to move it within the tab. Docking reuses the same viewer. With Apple Music, linked Spotify or SoundCloud, the cover spans the full height of the controls. On narrow screens, the title and progress bar get their own row.

Open **Lyrics** while playing a full track on YouTube, Apple Music or SoundCloud. When LRCLIB supplies timestamps, the current line appears 25% larger than the surrounding lines and starts in a light tint. A gentle highlight moves across the line. In Classic, the red words keep a faint glow until the next line. The words turn blue in Neon, orange in Carina and pink in Trifid. Lines farther from the center gradually fade and blur. The highlight follows individual words when they have timestamps. When only line timings are available, the highlight moves progressively across each line and finishes before the next one. Its pace is an estimate. With reduced motion enabled, the reader highlights the line and underlines the current word when it has a timestamp.

The words start directly below the **Lyrics** heading. On mobile, the player and lyrics start with solid backgrounds. A soft blur can appear once the rotating map sustains 60 fps. The timed highlight remains visible if the device needs to turn blur off. If you turn on reduced transparency or increased contrast, the background stays solid. Use the main player to check the song title, pause, resume or jump to another verse. Scroll to read ahead with all the lines in focus, then tap **Follow** to return to the current line.

On phones and tablets, tap **Lyrics** next to Affinity Loop on the player. Tap it again to close the reader. The app and the mobile website both keep the highlighted part of a long verse in view. In portrait, the compact player leaves room for three or five short lines. If you expand the video, fewer lines may fit. On short screens, look beside the text for **Close** and **Follow**.

On desktop, the reader opens just above the player at the same width. It opens with room for three short lines, even with a docked video. The current line stays in the middle. When you detach the video, the lyrics stay below it. Clicking the reader leaves it in place. Drag the title bar to move it or a lower corner to resize it. Your adjustments last through track changes. Close and reopen the reader or double-click either lower corner to restore the default size and position.

Lyrics stay in plain text when timings are missing or the player only has an Apple preview. A video with an extra introduction can shift the timing. Use **Change video** to try another recording. You can resize the reader alongside the video. If software volume has no effect, use the phone buttons. Tap the viewer if autoplay is blocked.

## YouTube on iPhone and iPad

In the native Sonexo app, start a YouTube song and choose **⋯ → Background play** in the player. Choose YouTube or YouTube Music before switching apps or locking the screen. Sonexo pauses its player and passes the video and current second to the selected app. That app controls seeking and requires [Premium with background playback enabled](https://support.google.com/youtube/answer/6308116?co=GENIE.Platform%3DiOS&hl=en) for background music. The Sonexo queue stays in Sonexo. If the selected app cannot open the link, you can return to Sonexo and press Play.

For a floating video, use Picture-in-Picture where supported.

1. Start the video and choose **Picture-in-Picture → Open in full screen**. Tap Play if needed.
2. Use the [system PiP button](https://support.apple.com/guide/iphone/iphcc3587b5d/ios) if available. Wait for the floating window before switching apps.
3. If the window closes or pauses when you launch Sonexo from the Home Screen, try the same video in Safari. [WebKit can limit PiP in installed web apps](https://bugs.webkit.org/show_bug.cgi?id=303885).
4. **Continue on YouTube** sends the video and its current position to YouTube. This option appears first in the Home Screen app. Music in PiP in the YouTube app requires [YouTube Premium](https://support.google.com/youtube/answer/7552722?co=GENIE.Platform%3DiOS&hl=en).

While the PiP window stays visible, Sonexo uses the same player for the next song in an album, playlist or Affinity Loop. For a single song, turn on **YouTube autoplay** and **Continuous playback** under **More options → Playback**. When Sonexo detects iOS PiP, it can follow the song with a related track. Closing the window stops these suggestions. An album or playlist still ends on its last track.

The system may close the floating window when YouTube switches videos, even if the next song starts. To bring the window back, return to Sonexo and tap the system PiP button again if available.

## Change the next suggestion

In **Songs**, open the star before starting Affinity Loop to [preview its choice](https://github.com/sr3m/sonexo/wiki/Affinity#refresh-or-keep-listening) without adding anything to the queue. Once Loop is on, **Up next** shows what will play. The star and percentage stay with the strongest direct match even if Loop needs to search the catalog.

Turn on **Adjust affinity → Different artist** and select **Apply**. Affinity Loop and automatic YouTube PiP suggestions wait until you’ve heard ten other distinct main artists before repeating an artist. Check **Up next** for the new pick. A manual queue choice takes priority and restarts the wait for that artist once playback begins. If no eligible track remains, the loop ends and suggests adjusting the filter.

[Affinity settings](https://github.com/sr3m/sonexo/wiki/Affinity) · [My Orbit](https://github.com/sr3m/sonexo/wiki/My-Orbit)

## Affinity Loop transitions

With compatible previews and data saver off, Sonexo prepares the next track six seconds from the end. The final three seconds use an equal-power crossfade once the next output starts. Cover motion follows playback when pausing or seeking. While the map turns, the incoming cover follows the same animation clock. With the camera still, Sonexo interpolates between player updates at the browser’s refresh rate. This allows smoother motion above 60 Hz without changing song timing.

Devices that restrict software volume or simultaneous outputs reuse one output and may pause briefly. Apple Music, Spotify and YouTube switch sequentially. Loop may try another candidate after a failure.

[Affinity and Loop](https://github.com/sr3m/sonexo/wiki/Affinity) · [Playlists and galaxies](https://github.com/sr3m/sonexo/wiki/Playlists)

### Source code

[floating-video.js](https://github.com/sr3m/sonexo/blob/9c2d868df1ca43be700e64600ec4fbf0b1baab17/src/features/player/floating-video.js) · [picture-in-picture.js](https://github.com/sr3m/sonexo/blob/3c4cea6d01f4bffd786aa5460069866c9367667a/src/features/player/picture-in-picture.js) · [lyric-reader.js](https://github.com/sr3m/sonexo/blob/9c2d868df1ca43be700e64600ec4fbf0b1baab17/src/features/player/lyric-reader.js) · [audio-session.js](https://github.com/sr3m/sonexo/blob/9c2d868df1ca43be700e64600ec4fbf0b1baab17/src/features/player/audio-session.js) · [youtube-playback.js](https://github.com/sr3m/sonexo/blob/3c4cea6d01f4bffd786aa5460069866c9367667a/src/services/youtube-playback.js) · [transport-dock.css](https://github.com/sr3m/sonexo/blob/cddb81d6e79c14c75218eaf9bb2250aa565e1406/src/features/player/transport-dock.css)

---

[Accounts and sync](https://github.com/sr3m/sonexo/wiki/Accounts)  ←  **5 of 9**  →  [Playlists and galaxies](https://github.com/sr3m/sonexo/wiki/Playlists)
