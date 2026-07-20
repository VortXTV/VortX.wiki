# Changelog

The full release-by-release history is in [CHANGELOG.md](https://github.com/VortXTV/VortX/blob/main/CHANGELOG.md), and every build is on the [releases page](https://github.com/VortXTV/VortX/releases). Recent highlights:

## 0.3.14 Beta 5 (pre-release, current)
- **The biggest Android release yet, in one build.** The native Android app gains VortX account sign-in with realtime profile sync, raw torrent playback through an in-process streaming server, a first Android TV experience, profiles, preference-driven ranking, downloads on phone and tablet, IPTV playlists, Picture-in-Picture with gestures on phones, and a long list of player fixes. See **[Installing on Android](Installing-on-Android)**.
- **Apple: the episode you pick is the episode you get.** A deep rework of episode identity ends wrong-episode playback across season packs, cached debrid sources, and fast episode switching, so the video, the details you see, and the saved progress all agree. Apple TV, iPhone, iPad, and Mac.
- **Field reports fixed.** Continue Watching returns on every device (#149), add-on subtitles come back with an optional my-languages filter (#148), subtitles no longer stick on Loading, and Dolby Vision holds instead of dropping to HDR10 (#148, #147). The remaining pre-glass surfaces move onto the shared glass design.

## 0.3.14 Beta 3 (pre-release)
- **Deeper Trakt and SIMKL:** check-in, one-to-ten ratings, a resume point from Trakt, and your Trakt lists and SIMKL plan-to-watch as their own Home rows.
- **An Apple TV Top Shelf** showing your Continue Watching on the system Home screen, and an opt-in **Match Frame Rate** for judder-free 24p film.
- **Android moves onto the libmpv player**, with trickplay scrub-preview capture, a real settings surface, and library transfer.

## 0.3.8 Beta 5 (pre-release)
- VortX now speaks **40 languages**, following your device automatically, with right-to-left layout for Arabic, Hebrew, Persian, and Urdu.
- **True Dolby Vision on iPhone and iPad** through Apple's AVPlayer, with an automatic fallback to the built-in player. Apple TV and Mac follow. (#76)
- A power-user wave: per-profile add-ons with health checks, Kids Mode, in-app debrid keys, one-tap quality presets, regex source filters, profile library export and import, Import from Stremio, Where to Watch, anime skip, an in-player frame grab, poster rating overlays, and eight seek-bar styles.

## 0.3.8 (pre-release)
- A free, **end-to-end-encrypted VortX account**: your profiles and settings sync across devices, with the server only ever holding ciphertext. Manage it on the web dashboard.
- In-app add-on install by manifest URL, a catalog manager, and optional TMDB-powered recommendations.

## 0.3.5
- **The VortX identity:** a gold-on-obsidian icon and an animated intro, in place with nothing reset. Adds Backup & Restore and a smarter best-stream picker.

## 0.3.0
- Native **iPhone, iPad, and Mac** apps join Apple TV at full parity on the same engine and player, replacing the iOS web host. Adds Live TV and torrents on the Mac.

## 0.2.44
- Torrents no longer take the streaming server down: the player read-ahead is now sized to the source, so a torrent stops growing in memory until the app is killed.
- Automatic performance mode for older Apple TVs (the Apple TV HD): a lighter path kicks in on its own so the remote stays responsive; every Apple TV 4K stays full.
- VortX Lite's bundle identifier changed to `com.stremiox.tv.lite` (install once over the previous VortX Lite).

## 0.2.43
- Watch Now now picks the genuinely best source, weighing file size and lossless audio.
- Smooth, predictable scrubbing.
- Sound reaches the TV and soundbars over HDMI eARC.

## 0.2.41
- Add to Library and Watch Later, a stream-link QR code, a richer source list, and an HDR compatibility toggle. Add-on torrents now find peers over TCP and TLS trackers.

See the [full changelog](https://github.com/VortXTV/VortX/blob/main/CHANGELOG.md) for everything, and [Roadmap](Roadmap) for what is next.
