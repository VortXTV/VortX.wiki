# Changelog

The full release-by-release history is in [CHANGELOG.md](https://github.com/VortXTV/VortX/blob/main/CHANGELOG.md), and every build is on the [releases page](https://github.com/VortXTV/VortX/releases). Recent highlights:

## 0.3.8 Beta 5 (pre-release, current)
- VortX now speaks **40 languages**, following your device automatically, with right-to-left layout for Arabic, Hebrew, Persian, and Urdu.
- **True Dolby Vision on iPhone and iPad** through Apple's AVPlayer, with an automatic fallback to the built-in player. Apple TV and Mac follow. (#76)
- A power-user wave: per-profile add-ons with health checks, Kids Mode, in-app debrid keys, one-tap quality presets, regex source filters, profile library export and import, Import from Stremio, Where to Watch, anime skip, an in-player frame grab, poster rating overlays, and eight seek-bar styles.

## 0.3.8 (pre-release)
- A free, **end-to-end-encrypted VortX account**: your profiles and settings sync across devices, with the server only ever holding ciphertext. Manage it on the web dashboard.
- In-app add-on install by manifest URL, a catalog manager, and optional TMDB-powered recommendations.

## 0.3.5
- **StremioX is now VortX:** a new name, a gold-on-obsidian icon, and an animated intro, in place with nothing reset. Adds Backup & Restore and a smarter best-stream picker.

## 0.3.0
- Native **iPhone, iPad, and Mac** apps join Apple TV at full parity on the same engine and player, replacing the iOS web host. Adds Live TV and torrents on the Mac.

## 0.2.44
- Torrents no longer take the streaming server down: the player read-ahead is now sized to the source, so a torrent stops growing in memory until the app is killed.
- Automatic performance mode for older Apple TVs (the Apple TV HD): a lighter path kicks in on its own so the remote stays responsive; every Apple TV 4K stays full.
- The Lite build's identifier changed to `com.stremiox.tv.lite` (install once over the previous Lite build).

## 0.2.43
- Watch Now now picks the genuinely best source, weighing file size and lossless audio.
- Smooth, predictable scrubbing.
- Sound reaches the TV and soundbars over HDMI eARC.

## 0.2.41
- Add to Library and Watch Later, a stream-link QR code, a richer source list, and an HDR compatibility toggle. Add-on torrents now find peers over TCP and TLS trackers.

See the [full changelog](https://github.com/VortXTV/VortX/blob/main/CHANGELOG.md) for everything, and [Roadmap](Roadmap) for what is next.
