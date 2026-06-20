<p align="center">
  <img src="https://raw.githubusercontent.com/VortXTV/VortX/main/docs/vortx-banner.svg" width="460" alt="VortX">
</p>

<p align="center">
  <strong>Everything. VortXed.</strong><br>
  Video, Audio, Live TV. Native on every screen.
</p>

<p align="center">
  <a href="https://github.com/VortXTV/VortX/releases/latest"><img src="https://img.shields.io/github/v/release/VortXTV/VortX?label=latest&color=4c8dff" alt="Latest release"></a>
  <a href="https://github.com/VortXTV/VortX/releases/latest"><img src="https://img.shields.io/github/downloads/VortXTV/VortX/total?color=4c8dff" alt="Downloads"></a>
  <a href="https://github.com/VortXTV/VortX/blob/main/LICENSE"><img src="https://img.shields.io/github/license/VortXTV/VortX?color=4c8dff" alt="License"></a>
  <img src="https://img.shields.io/badge/platforms-tvOS%20%C2%B7%20iOS%20%C2%B7%20iPadOS%20%C2%B7%20macOS-4c8dff" alt="Platforms">
</p>

---

Apple pulled Stremio from the App Store. The official answer was sideloadable IPAs, but on **Apple TV** the only option is "Stremio Lite," which is deliberately feature limited. VortX closes that gap: a fully native Apple TV client on the same Rust engine the official apps use, with native iPhone, iPad, and Mac builds alongside it. A free, end-to-end-encrypted account syncs your profiles and settings across them.

It is not a replacement for the official apps, it is not affiliated with anyone, and it bundles no content and no add-ons. You sign in with your own account and bring your own add-ons.

## Jump to

| | |
|---|---|
| 📥 **[Installing](Installing)** | Sideload on Apple TV, iPhone, or iPad |
| ✨ **[Features](Features)** | Everything the app does, with screenshots |
| 🧩 **[Full vs Lite](Full-vs-Lite)** | Which Apple TV build to pick |
| 🛠 **[Building from Source](Building-from-Source)** | Build the IPAs yourself |
| ❓ **[FAQ](FAQ)** | Unsigned builds, privacy, the server |
| 🩺 **[Troubleshooting](Troubleshooting)** | When something is not working |
| 🗺 **[Roadmap](Roadmap)** | Shipped, and what is next |

## A look at it

The home screen, with your real Continue Watching and every catalog from your add-ons. Whichever title you focus fills the screen with its artwork, and the focused card carries a soft glow in your accent color.

![Home](https://raw.githubusercontent.com/VortXTV/VortX/main/docs/screenshots/home.png)

Full-bleed movie and series pages, with Watch Now ranking every source as your add-ons answer.

![Streams](https://raw.githubusercontent.com/VortXTV/VortX/main/docs/screenshots/streams.png)

A native libmpv player with real HDR and Dolby Vision output, skip intro and credits, stall recovery, and a stream link you can send to your phone as a QR code.

![Player](https://raw.githubusercontent.com/VortXTV/VortX/main/docs/screenshots/player.png)

More screens are on the **[Features](Features)** page.

## The short version of what you get

- **Native on the real engine.** No WebKit on tvOS, so the Apple TV app is fully native SwiftUI on stremio-core compiled straight in. Your catalogs, library, and Continue Watching come out right because the real engine builds them.
- **The codecs actually work.** TrueHD and Atmos, DTS-HD MA, EAC3, 4K, HDR, and Dolby Vision all play through libmpv, with real HDR and Dolby Vision output to your TV.
- **Sources ranked for you.** Watch Now ranks every source from every add-on and plays the best with one press, with a two-level quality picker and a full labeled list one button away.
- **Torrents and debrid.** The Full build streams torrents through an embedded server; debrid and direct links play on both builds.
- **Free profiles.** A "Who's watching?" picker, per-profile themes and history, an optional PIN, and optionally a separate account per profile.
- **Seamless binge.** The next episode is fetched, ranked, and warmed up before the credits, locked to the same release group so quality never jumps mid-season.

The complete list is on **[Features](Features)**.

## Not affiliated

An independent community project, not affiliated with or endorsed by Stremio, Anthropic, or Apple. All names and trademarks belong to their owners. What you watch, and whether it is legal where you live, is on you.
