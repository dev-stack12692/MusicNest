# Discord Rich Presence in MusicNest

**Official notes for MusicNest v1.4.4**

---

## What RPC is

RPC stands for Remote Procedure Call. In Discord, Rich Presence uses it to show, on your Discord profile, what you are doing right now.

For MusicNest, that is the song you are listening to.

## What MusicNest sends

A small data packet, metadata only:

- song name
- artist
- album
- song length and current position (this drives the progress bar)
- album art URL

Nothing else goes into the packet.

## How it works

1. Turn Rich Presence on at **Settings > Privacy > Discord RPC**.
2. When a song actually starts playing, MusicNest builds the packet.
3. The packet goes to the **Discord app installed and signed in on the same device**, through Discord's local RPC bridge. Nothing goes through MusicNest servers, and there is no relay bot.
4. Discord then shows on your profile:
   - "Listening to MusicNest"
   - the song name
   - artist • album (or the playlist name, when you started from a playlist)
   - a live progress bar
   - two buttons: **Get MusicNest** and **Join Server**
5. The card clears when playback stops, or when RPC is switched off.

## Version

MusicNest v1.4.4 uses the Discord Social SDK **1.11.24259**, the latest at the time of release.

## Privacy

- Only the metadata above is sent, and only while a song is playing and RPC is switched on.
- MusicNest never asks for your Discord password, token or login.
- No listening data is sent to MusicNest servers.
- Switching RPC off stops sharing immediately and clears the card from your profile.

## Requirements

- The Discord app installed and signed in on the same phone as MusicNest.
- MusicNest v1.4.4 or newer.

## Troubleshooting

**The card is not showing**

- Check that the switch at **Settings > Privacy > Discord RPC** is on.
- Make sure a song is actually playing, not paused.
- Open Discord and check your own profile. Close both apps and open them again: MusicNest first, then Discord, then play a song.

**The card is stuck on an old song**

- Turn the switch off and on again to rebuild the connection.
- Restart the Discord app. It has to be running to receive updates.

**The card keeps disappearing**

- Android battery optimisation can stop the Discord app in the background. Excluding Discord from battery optimisation fixes this on most phones.

**Buttons are missing**

- Some Discord builds do not render custom buttons. The rest of the card still works.

**Still not working**

- Update the Discord app to the latest version from the Play Store, then try again.

## Links

- Website: https://musicnest.me
- MusicNest v1.4.4 release: https://github.com/dev-stack12692/MusicNest/releases/tag/v1.4.4
