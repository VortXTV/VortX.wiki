# Installing on Android

> **On an Apple device?** iPhone, iPad, and Apple TV install as sideloaded IPAs, and the Mac installs from a `.dmg`. See **[Installing on iPhone, iPad, and Apple TV](Installing)** and **[Install on Mac](Install-on-Mac)**.

VortX ships a native Android app as an APK, attached to the **[latest release](https://github.com/VortXTV/VortX/releases/latest)**. It runs on Android phones, tablets, and Android TV. There is nothing to re-sign and no weekly expiry the way the Apple sideloads have: you install the APK and it stays, and later versions update in place.

The Android app is in beta. It is verified by build and by code review, and the beta testers are the hardware pass, so if something is off, export the diagnostic log from Settings and open an [issue](https://github.com/VortXTV/VortX/issues).

> **This is a debug-signed beta.** The APK is signed with a debug key for testing, not a store release key, so Android treats it as an app from an unknown source. That is expected, not a sign anything is wrong: every line of code is in [the repo](https://github.com/VortXTV/VortX), the build is produced by the public [GitHub Actions workflow](https://github.com/VortXTV/VortX/tree/main/.github/workflows), and each release lists a SHA-256 checksum (`SHA256SUMS-android.txt`) so you can confirm your download matches what was published.

## Install on a phone or tablet

1. On your Android device, open the **[latest release](https://github.com/VortXTV/VortX/releases/latest)** and download the APK, `VortX-Android-v<version>.apk` (for example `VortX-Android-v0.3.14-beta.5.apk`).
2. Open the file from your browser's downloads, your notification shade, or your file manager.
3. Android asks whether to allow installs from this source the first time. Tap through to **Allow from this source** (see below), then come back.
4. Tap **Install**, then **Open**.

That is the whole install. Sign in with your VortX account to sync your profiles across devices, add your own add-ons, and you are set. Nothing is bundled.

## Allowing installs from an unknown source

Because VortX is not on the Play Store, Android gates the install behind a one-time permission on the app you are installing from (your browser, or your file manager):

- **When the install prompt appears**, it offers a shortcut straight to the right screen. Toggle **Allow from this source** on, then press back and continue.
- **To set it by hand** (Android 8 and later): **Settings > Apps > Special app access > Install unknown apps**, pick the app you download or open the APK with (for example Chrome or Files), and turn on **Allow from this source**.
- **Older Android (7 and earlier)** has a single **Settings > Security > Unknown sources** switch instead.

This permission is per app and only needs granting once. You can turn it back off afterward if you prefer.

## Install on Android TV

**The quick way:** open the **Downloader** app on your TV and enter **`dl.vortx.tv`** in the URL field. It always fetches the newest VortX APK, so the same address keeps working for every future release.

Android TV has no browser and no touch, so you bring the APK over one of two ways.

**A sideloading helper app (Downloader-style).** Install a file-downloader app from the Play Store on the TV, the kind that takes a URL and fetches a file. On a phone or computer, open the **[latest release](https://github.com/VortXTV/VortX/releases/latest)**, copy the APK asset's direct download link, and enter that URL in the downloader on the TV. When it finishes, open the download and install it, allowing installs from the downloader when prompted (the same **Install unknown apps** permission as above, granted to the downloader app).

**Or `adb install` from a computer.** On the TV, open **Settings > Device Preferences > About** and click **Build** seven times to unlock **Developer options**, then turn on **USB debugging** (or network debugging). From a computer with the Android platform tools, connect over USB or run `adb connect <tv-ip>`, then:

```
adb install VortX-Android-v0.3.14-beta.5.apk
```

Approve the debugging prompt on the TV the first time. To update later, add `-r` to install over the existing app: `adb install -r VortX-Android-v<version>.apk`.

## Updating

Download the newer `VortX-Android-v<version>.apk` and install it over the top, the same way you installed the first one. The build is signed with the same key across releases, so it updates in place rather than installing side by side, and your sign-in, profiles, and settings carry over.

> **Heads up:** if a new build does not seem to take, uninstall first and reinstall, then confirm the version shown in Settings. Your account keeps your profiles and sync, so a clean reinstall does not lose them.

## What works today

The Android beta already covers a lot. Where a feature is phone-side or TV-side today, it is called out honestly, so you know what to expect on each screen.

**On a phone and tablet:**

- **VortX account sign-in with realtime profile sync.** Sign in and your profiles, other members' watch overlays, and profile deletions sync live with your other devices, on the same account and end-to-end encryption as everywhere else.
- **Raw torrents play.** An in-process streaming server runs inside the app, so torrent sources play directly, the same engine lane the Apple apps use. Debrid and direct links play too.
- **Profiles**, with per-profile watch isolation, so one household member's progress never bleeds into another's.
- **Preference-driven source ranking**, by your quality and provider preferences, with Smart Source auto-pick and source pins.
- **Offline downloads** (phone and tablet), with a real queue, a storage policy, and pause and resume.
- **IPTV playlists.** Add M3U and Xtream playlists with XMLTV guide data in Settings and play your live channels.
- **Picture-in-Picture and gestures.** PiP, swipe gestures for brightness, volume, and seeking, and a system media session with lock-screen and notification controls, headset, and assistant handling.
- **1080p trailers and subtitle fetching**, plus add-on reorder and toggle, mark-watched from a card, and a player lock.
- **A hardened player.** Correct end-of-file versus error handling with a stall watchdog and loading spinner, correct aspect ratio, real Home hero backdrops, landscape lock, 10-second seeks, next-episode, and automatic retry when a source goes bad. A bad source never marks an episode watched.

**On Android TV:**

- **A native 10-foot leanback experience:** Home, Detail, and playback, plus Discover, Library, Search, and Settings, on a proper TV navigation shell.
- **Raw torrents play** through the same in-process streaming server, alongside debrid and direct links.
- **Profiles** with per-profile watch isolation.
- **Preference-driven source ranking** (Smart Source auto-pick and source pins are managed on the phone).
- **IPTV playlists** and **1080p trailers with subtitle fetching**.
- **Your synced account state** from your other devices shows on the TV.

**Still phone-side for now:** you sign in to your VortX account on the phone, and the TV reads that synced state; sign-in on the TV itself, plus library, settings, and API-key sync, are being ported. System media and notification-shade controls, Picture-in-Picture, and gestures are phone features today. Downloads are phone and tablet. A few player conveniences (landscape lock, 10-second seeks, next-episode, and automatic bad-source retry) are on the phone; on the TV, when a source fails you pick another from a manual fallback.

This is the beta that decides the Android line, so reports here shape all of it.

Something not working? See **[Troubleshooting](Troubleshooting)**.
