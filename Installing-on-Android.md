# Installing on Android

**Beta 3 · Build 307** · [Full APK with mpv and Media3](https://github.com/VortXTV/VortX/releases/download/v0.5.8-beta.3/VortX-0.5.8-full-mpv-universal.apk) · [Play APK with Media3](https://github.com/VortXTV/VortX/releases/download/v0.5.8-beta.3/VortX-0.5.8-play-media3-universal.apk)

[TV & mobile setup](https://vortx.tv/docs/android) · [Discord](https://discord.gg/p4cyzFYfNm)

> **On an Apple device?** iPhone, iPad and Apple TV install from an `.ipa`, and the Mac installs from a `.dmg`. See **[Installing on iPhone, iPad and Apple TV](Installing)** and **[Install on Mac](Install-on-Mac)**.

VortX for Android comes as an `.apk` file on the **[Build 307 release](https://github.com/VortXTV/VortX/releases/tag/v0.5.8-beta.3)**. It needs Android 8.0 or later. Each APK includes the phone, tablet and Android TV versions of the app, so the same file works on all of them. VortX signs the APKs. Keep the same edition for updates.

The Android app is newer than the Apple apps, so some features and polish reach it later. If something is off, export a diagnostic log from Settings and [open an issue](https://github.com/VortXTV/VortX/issues).

## Pick your build

There are two builds. They differ in the player they use.

| Build | File name ends in | What it plays with |
|---|---|---|
| **mpv build** | `mpv-universal.apk` | The mpv player, and Android's Media3 player as well. The larger download. |
| **Media3 build** | `media3-universal.apk` | Android's Media3 player only. The smaller download. |

**Not sure? Pick the mpv build.** It includes both players. A few options need mpv, such as anime upscaling, so the Media3 build leaves them out.

The release also has an `.aab` file. That is for app stores, and you cannot install it directly.

Both builds are the same app on your device, so you have one or the other installed, not both. The APKs are signed by VortX, so a newer release of the same build installs over the old one, and each release lists SHA-256 checksums so you can check that your download matches what was published.

## Install on a phone or tablet

1. On your device, open the **[Build 307 release](https://github.com/VortXTV/VortX/releases/tag/v0.5.8-beta.3)** and download the APK for the build you picked.
2. Open it from your browser's downloads, the notification shade or a file manager.
3. The first time, Android asks whether to allow installs from that app. Allow it (see below), then go back.
4. Tap **Install**, then **Open**.
5. Sign in with your VortX account, or set up on the device, then add your add-ons and services. VortX comes with no content.

## Allowing installs from an unknown source

VortX is not on the Play Store, so Android asks for a one-time permission on the app you install from, such as your browser or file manager.

- **When the install prompt appears,** it offers a shortcut to the right screen. Turn on **Allow from this source**, then go back and continue.
- **To set it by hand:** open **Settings > Apps > Special app access > Install unknown apps**, pick the app you download or open the APK with, and turn on **Allow from this source**. The exact menu names can differ from one device maker to another.

The permission is per app and only needs granting once. You can turn it off again afterwards.

## Install on Android TV

Android TV has no touch screen, so you bring the APK over in one of these ways.

**A downloader app.** Install a downloader app on the TV from its app store, the kind that fetches a file from a web address. Then either:

- open [dl.vortx.tv](https://dl.vortx.tv/) to download the Full APK, or
- on a phone or computer, open the [Build 307 release](https://github.com/VortXTV/VortX/releases/tag/v0.5.8-beta.3), copy the download link of the APK you want, and enter that link in the downloader app.

When the download finishes, open it and install, allowing installs from the downloader app when asked.

**`adb` from a computer.** On the TV, turn on Developer options and USB or network debugging. The menu for this differs between TVs. From a computer with the Android platform tools, connect to the TV (for example `adb connect <tv-ip>`), then run:

```
adb install <the-apk-you-downloaded>.apk
```

Approve the debugging prompt on the TV the first time. To update later, use `adb install -r` with the newer APK.

## Updating

- **Install the newer APK of the same build over the top**, the same way you installed the first one. It updates in place, and your sign-in, profiles and settings carry over.
- **Do not uninstall just to update.** Uninstalling removes anything kept only on the device.
- **If Android refuses the update,** write down the exact message and include it in an [issue](https://github.com/VortXTV/VortX/issues), rather than uninstalling to get around it.

## What the Android app does

- **Phone, tablet and TV in one app**, with a TV interface made for the remote.
- **Your VortX account**, with profiles, watch progress and settings synced with your other devices. You can sign in on the phone or on the TV itself.
- **Add-ons and ranked sources**, with your add-ons' catalogs, a ranked source list and quality choices.
- **Many ways to play**: debrid services, torrents through the built-in streaming server, usenet, Plex, Jellyfin and Emby, network shares, and live TV playlists with a channel guide.
- **Downloads** to watch offline.
- **Picture-in-Picture and swipe gestures** for brightness, volume and seeking on phones.
- **Google Cast** for compatible sources.
- **Trakt and SIMKL**, optional Stremio import, and backup and recovery tools.

For everything else, see **[Features](Features)**. Something not working? See **[Troubleshooting](Troubleshooting)**.
