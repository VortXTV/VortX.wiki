# Changelog

The full release-by-release history is in [CHANGELOG.md](https://github.com/mamaclapper/StremioX/blob/main/CHANGELOG.md), and every build is on the [releases page](https://github.com/mamaclapper/StremioX/releases). Recent highlights:

## 0.2.44 (prerelease)
- Torrents no longer take the streaming server down: the player read-ahead is now sized to the source, so a torrent stops growing in memory until the app is killed.
- Automatic performance mode for older Apple TVs (the Apple TV HD): a lighter path kicks in on its own so the remote stays responsive; every Apple TV 4K stays full.
- The Lite build's identifier changed to `com.stremiox.tv.lite` (install once over the previous Lite build).

## 0.2.43
- Watch Now now picks the genuinely best source, weighing file size and lossless audio.
- Smooth, predictable scrubbing.
- Sound reaches the TV and soundbars over HDMI eARC.

## 0.2.41
- Add to Library and Watch Later, a stream-link QR code, a richer source list, and an HDR compatibility toggle. Add-on torrents now find peers over TCP and TLS trackers.

See the [full changelog](https://github.com/mamaclapper/StremioX/blob/main/CHANGELOG.md) for everything, and [Roadmap](Roadmap) for what is next.
