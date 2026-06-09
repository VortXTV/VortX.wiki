# StremioX

An independent, updated Stremio client for Apple devices: a fully native Apple TV app built on `stremio-core`, plus iPhone and iPad.

Stremio stopped updating its Apple builds after February 2026 and quietly pulled the download links, while the Android, Windows, and web apps kept moving. StremioX exists to close that gap. It is not affiliated with Stremio, and it takes nothing away from their apps. You sign in with your own account and bring your own add-ons.

## Start here

- **[Installing](Installing)** — sideload the IPA on Apple TV, iPhone, or iPad.
- **[Building from Source](Building-from-Source)** — build the unsigned IPAs yourself.
- **[Roadmap](Roadmap)** — what is shipped and what is next.
- **[FAQ](FAQ)** — unsigned builds, privacy, the bundled server, and more.

## What you get

**Apple TV** is a fully native SwiftUI app running on `stremio-core`, the same Rust engine the official apps use, compiled straight in. Because the real engine does the work, your catalogs, library, and Continue Watching come out right. It plays in a native libmpv player (MPVKit) with a seekable scrubber, hold-to-seek, audio and subtitle track selection with sync, aspect modes, subtitle styling, and resume.

**iPhone and iPad** host Stremio's live web interface and play the stream in the same native libmpv player, with a hand-off to Infuse or VLC. A native client on the engine is in progress.

## Not affiliated

An independent community project, not affiliated with or endorsed by Stremio, Anthropic, or Apple. All names and trademarks belong to their owners.
