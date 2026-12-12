# Discord Rich Presence in MusicNest

MusicNest can show the song you are listening to on your Discord profile, so friends see it next to your name without you typing anything.

This page explains what it shows, how to turn it on, what leaves your phone, and what to do when it does not appear.

---

## What shows on your profile

When presence is on and a song is playing, your Discord profile shows:

- **Listening to MusicNest** as the header
- **the song title**
- **the artist, then the album** - or the name of the playlist you started from, if you played from a playlist
- **a progress bar** that matches the audio, so it moves as the song plays
- **the album cover**
- **two buttons:** `Get MusicNest` opens https://musicnest.me, and `Join Server` opens the MusicNest Discord server invite

Tapping the album cover also opens https://musicnest.me.

Discord's card has room for a header and two lines of text, which is why the album shares the second line with the artist rather than sitting on its own line.

---

## How to turn it on

1. Install the **Discord app** on the same phone and sign in to your account.
2. Open MusicNest and go to **Settings > Privacy**.
3. Find **Discord Rich Presence** and turn the switch on.
4. Play a song. Presence is sent when audio actually starts, not when you tap a track.
5. Open Discord and check your own profile - the card should be there.

Presence is **off by default**. Nothing is shared until you turn the switch on, and the setting is remembered: once you turn it on, it stays on across app restarts and updates.

### What you need

- The Discord app, installed and signed in, on the **same phone** as MusicNest.
- A song actually playing. Paused playback does not show a card.

If the Discord app is not installed or not signed in, MusicNest tells you that presence is not available and sends nothing.

---

## How it works

MusicNest talks to the Discord app on your phone through Discord's official Social SDK, over Discord's local RPC transport.

```
MusicNest player  ->  presence bridge  ->  Discord Social SDK  ->  Discord app on your phone
```

- There is **no relay bot** and **no server of ours** in this path. MusicNest does not run a presence backend, and your listening does not pass through any MusicNest service.
- MusicNest never asks for your **Discord password, an account token, or a QR login**.
- Nothing is posted to Discord's servers by MusicNest directly; the Discord app on your phone decides what to display.

If a particular Discord build refuses the fullest card, MusicNest steps down rather than showing nothing: first without the images and buttons, and finally as a plain "Listening to MusicNest" line with the song.

---

## What leaves your phone, and when

Only while **both** of these are true: the switch is on, and a song is playing.

What is sent, to the Discord app on your phone:

| Data | Why |
| --- | --- |
| Song title | The first line of the card |
| Artist | The second line of the card |
| Album or playlist name | The second line, after the artist |
| Playback position and track length | The progress bar |
| Cover image link | The artwork on the card |

What is **never** sent:

- Your Discord account details, password or token
- Your listening history or statistics
- Your files, your library, or your device storage contents
- Any audio

**Pausing or stopping clears the card.** Turning the switch off clears it immediately and stops all presence updates. Uninstalling MusicNest removes the card too, because the app that owns the activity is gone.

---

## Troubleshooting

**The card does not appear**

1. Check the switch: **Settings > Privacy > Discord Rich Presence** should be on.
2. Make sure a song is actually playing, not paused.
3. Open Discord and check your profile from the Discord app itself - the card is on your profile, not in the member list.
4. Close both apps completely and open them again: MusicNest first, then Discord, then play something.

**It worked before and stopped**

- Turn the switch off, then on again. This re-establishes the connection to the Discord app.
- Restart the Discord app. Android sometimes stops it in the background, and presence needs the Discord app running to receive updates.
- Check battery optimisation: if Android is aggressively restricting **Discord**, presence updates can stop. Excluding Discord from battery optimisation fixes this on most phones. The same applies to MusicNest on very aggressive ROMs.

**The card shows but the buttons are missing**

Some Discord builds do not render custom buttons. The rest of the card still works; MusicNest drops the buttons rather than failing the whole update.

**It says presence is not available**

That means the Discord app is not installed, not signed in, or not reachable on this phone. Install or open Discord, sign in, then try the switch again.

**Older Discord builds**

Very old Discord builds may not accept the full card. You will see a simpler card rather than an error.

---

## Privacy summary

- **Off by default.** You turn it on yourself.
- **On-device only.** The update goes to the Discord app on your phone, not to a MusicNest server.
- **No credentials.** No Discord password, token or QR login is ever requested.
- **Only playback details.** Title, artist, album or playlist, position and cover link - nothing else.
- **Stops when you stop.** Pause, stop, or turn the switch off and the card clears.

If you would rather not share what you are listening to, leave the switch off. Everything else in MusicNest works exactly the same.

---

## Questions

- Website: https://musicnest.me
- Discord: https://discord.gg/8q2Uc7JR97
