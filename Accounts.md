[Home](https://github.com/sr3m/sonexo/wiki)  /  Accounts and sync  ·  [Open Sonexo](https://www.sonexo.app/)

**Saved songs** shows likes and bookmarks together in **My library**. If a song has both, remove both marks to take it off the list. Frequent plays alone only add it to My Orbit.

## Use Google and a password with the same library

If you already have a Sonexo username, **sign in with it first**. Creating a separate Google profile can leave you with two libraries.

1. Open **More → My profile**. Check your library under **More → Saved**. Music services have their own section under **More → Playback**.
2. Choose **Link Google account**. Confirm your Sonexo password. Profiles created through Apple need an Apple sign-in within the last ten minutes.
3. Choose a Google identity without an existing Sonexo profile. Complete any checks in Google's official window.
4. Save a test track and let it sync. Sign out and verify the track with Google, then with your original credentials. Both should open the same library.

Existing profiles stay separate. Account deletion still uses the original method. Local passwords are 12–128 characters long. There is no local email recovery, so use a password manager.

## Sign in on iPhone and iPad

If the [native app](https://github.com/sr3m/sonexo/wiki/Development#ios-and-ipados) asks you to add a username and password in a browser, update to build 8 or later. You can use your existing Google or GitHub sign-in.

1. Open **My profile → Continue with Google or GitHub**.
2. Choose the same provider and account you use for Sonexo on the web. Complete any checks in the system browser.
3. When the sheet closes, check **My library** and **My Orbit** in the app. If you canceled or the request expired, start again from **My profile**.

The app and Safari keep separate sessions. You can also enter your Sonexo username and password directly in **My profile** if you already have them. To link another sign-in method, confirm account deletion through a provider or connect Spotify, open your existing profile in the browser.

## Understand permissions

Open **More options → Playback → Spotify** or **My library → Music services**. If you see **Link to my profile**, authorize your Spotify Premium account. Sonexo returns to your selection. Press **Play** if your browser asks for a gesture. In a new tab or on another device, sign in to the same Sonexo profile and choose **Spotify** to use the saved connection.

**Stop using Spotify** releases the browser player and keeps the link. **Unlink** removes the saved connection from the profile. To revoke access at Spotify, visit [Connected apps](https://www.spotify.com/account/apps/). Your Sonexo sign-in stays separate from music playback.

| Action | Provider | Access |
|---|---|---|
| Username sign-in | Sonexo | Session and private library |
| Google, GitHub or Apple sign-in | Identity provider and Sonexo | Corresponding profile when enabled |
| MusicKit or Spotify playback | Music service | Playback authorization and applicable subscription |
| Private YouTube playlist | Google | Write permission requested at export |

If Google asks for a second factor, complete it there. A failure on return can also involve the registered origin, session or storage. Check those before attributing the error to two-factor authentication.

## Sync across devices

The server session lasts 30 days. A revision tracks language, theme, covers, weights, filters, map view, YouTube settings, saved songs, galaxies, mixes, playlists and harmony preferences. My Orbit activity syncs in separate batches.

If two devices load revision 7, the first successful save advances it to 8. The other write based on 7 gets a conflict. Note the pending edit, reload the profile and check what was saved before retrying. Preserve local data while troubleshooting.

| Symptom | Check |
|---|---|
| Missing Google button | Provider availability and authorized web origin |
| Empty library after Google sign-in | Selected identity and original username. Verify saves with the original method. |
| Linking fails | Existing links, a separate Google profile or expired confirmation |
| Missing updates | Account and network. Wait before retrying if the server is unavailable. |

[Development and testing](https://github.com/sr3m/sonexo/wiki/Development) · [API and troubleshooting](https://github.com/sr3m/sonexo/wiki/API)

### Source code

[profiles.js](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/server/profiles.js) · [identity.js](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/server/identity.js) · [private-json.js](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/server/private-json.js) · [auth.js](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/api/auth.js)

---

[My Orbit](https://github.com/sr3m/sonexo/wiki/My-Orbit)  ←  **4 of 9**  →  [Playback and video](https://github.com/sr3m/sonexo/wiki/Playback)
