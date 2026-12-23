# Privacy Policy for MusicNest

**Effective Date:** December 23, 2026

MusicNest is free to use. This page says plainly what the app collects. Playing music, your local files and your playlists stay on your device. A few features use online services, listed below.

---

## 1. What the app collects

**MusicNest keeps no profile of you on any server of ours.** MusicNest 1.4.5 has no analytics, no crash reporting and no account of its own. There is no Firebase Analytics, no Crashlytics and no usage tracking of any kind in the build. The only Firebase code in the build is a small serialization helper that ships with Google Cast; it collects nothing. The only things that reach our own servers are what a feature needs to work: a track ID and session code in a Jam session, and the song details sent to fetch lyrics.

- **Playlists, likes, history, downloads and settings** stay in the app's storage on your device. They are not uploaded anywhere.
- **Signing in (optional).** If you connect your YouTube Music account to use your own library, you sign in to Google on a Google page. The session stays on your phone; MusicNest never sees your password.
- **Spotify (optional).** If you connect Spotify you paste a Spotify session token (the sp_dc cookie) or a playlist link. The token stays on your phone and is used to ask Spotify for your liked tracks, search results, canvas videos and playlist contents. MusicNest never sees your Spotify password.

We do not sell your data and we show no ads in the app.

---

## 2. On-device storage

- **Playlists and history:** playlists, recently played, favorites and queue are stored in a local database on your device.
- **Settings:** appearance, lyrics style and other preferences are stored locally.
- **Local audio:** with media permission, MusicNest scans your device storage only to build an on-device list for playback. File lists are not uploaded.

---

## 3. Other online services

- **Streaming and metadata:** to play and show songs, the app contacts YouTube / YouTube Music and music metadata services with the song title and artist.
- **Lyrics:** the title, artist and duration of the song you are playing are sent to the lyrics provider you have selected, to fetch the lyrics for that song.
- **Listen Together (Jam):** session codes and the current track ID go through a relay server (jam.clashgram.org by default, with jam.clashprojects.qd.je as an alternate) so the devices in a session stay in sync. The relay sees the session code and which track is playing, not who you are.
- **Scrobbling (optional, off unless you turn it on):** if you connect Last.fm or ListenBrainz, the title, artist, album and the time you played are sent to that service with your own account token, so the play appears on your profile.
- **Casting (optional):** if you cast to a device, MusicNest looks for Cast devices on your local network and sends the stream to the one you pick. That search is why the app asks for Wi-Fi access.
- **Discord presence (optional):** this talks to the Discord app installed on the same phone. It never asks for your Discord password and does not go through a server of ours.
- **Playlist import:** the link you paste is read to get the public track list.
- **Updates:** the app asks GitHub for the latest release so it can tell you a new version exists.

Those services have their own privacy policies and see your IP address.

---

## 4. Android permissions

- `READ_MEDIA_AUDIO` / `READ_EXTERNAL_STORAGE`: play audio files on your device.
- `INTERNET` / `ACCESS_NETWORK_STATE`: streaming, lyrics, imports and update checks.
- `FOREGROUND_SERVICE` and media playback: background playback and notification controls.
- `POST_NOTIFICATIONS`: playback and update notifications.
- `RECORD_AUDIO`: only for the audio recognition feature, and only while you are using it.
- `CAMERA`: only to scan a QR code, for example to join a session. The app does not take photos or record video.
- `FOREGROUND_SERVICE_MEDIA_PROJECTION`: only while you use song recognition, to listen to the audio playing in another app.
- `WRITE_EXTERNAL_STORAGE`: save downloads to your phone.
- `RECEIVE_BOOT_COMPLETED`: restore your playback notification after a restart.
- `ACCESS_WIFI_STATE` / `CHANGE_WIFI_MULTICAST_STATE`: find Cast devices on your network.
- `REQUEST_INSTALL_PACKAGES`: install a new version when you tap the update.
- `WAKE_LOCK` / `VIBRATE`: keep playback alive and drive haptic feedback.

The app does not ask for your location and does not ask for Bluetooth access.

---

## 5. Your choices

You can use the app without signing in to anything. There is no analytics switch to hunt for, because there is no analytics. To remove everything the app has stored, clear its data in Android settings or uninstall it; that deletes your playlists, history, downloads and settings from the phone. Questions or a takedown request: support@musicnest.me.

---

## 6. Updates

We may update this policy as the app changes. The Effective Date above will change when we do.
