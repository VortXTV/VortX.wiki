# FAQ

### How do I start a Watch Party?

Choose an adult profile, sign in and open **Watch Party → Start a party**. Share the invitation privately. [Watch Party and chat](Watch-Party) covers TV pairing and host controls.

### Where can I find a guide or ask a question?

[Search the guide](https://vortx.tv/docs/) or use **/vix ask** on [Discord](https://discord.gg/p4cyzFYfNm). Include your device and the task. Keep codes, private links and backups off public channels.

### Why are the iPhone, iPad and Apple TV apps unsigned?

VortX is not on the App Store, so the IPAs are published unsigned and you sign them yourself with a sideloading tool. Nothing runs under anyone else's signature. The Mac app has an ad hoc signature and is not notarized, and the Android APKs are signed by VortX, so a newer release of the same build installs over the old one. See **[Installing](Installing)**, **[Install on Mac](Install-on-Mac)** and **[Installing on Android](Installing-on-Android)**.

### How do I know a download is the real one?

Download only from the [official releases page](https://github.com/VortXTV/VortX/releases). Each release lists SHA-256 checksums for its files and a CI provenance file that records the source and the build run behind each package. Checksums show that your file matches what was published. They do not replace deciding whether you trust the publisher.

### Is all of VortX open source?

The app code in the [public repository](https://github.com/VortXTV/VortX) is licensed under GPL-3.0. The VortX engine (accounts, sync, add-ons and streaming) that ships in the release packages is not part of the public repository and has its own terms, so you cannot rebuild a complete package from the public repository alone. See **[Building from Source](Building-from-Source)**.

### What does VortX connect to?

The VortX account and catalog services, the add-ons and services you set up, and any optional integrations you turn on, such as Trakt or SIMKL. When you play something, VortX connects to wherever that video is hosted, and when you play a torrent, it also connects to other peers.

### Is my account data private?

Your VortX account data, such as profiles, settings and watch progress, is synced with end-to-end encryption. Treat backup files and exported diagnostics as private, and never post passwords, tokens, private source links, backup files or encryption keys in a public issue.

### Does it come with content?

No. VortX does not include a movie or TV subscription and does not host content. It comes with a metadata add-on so catalogs and artwork show up, but no streams. You add the sources yourself: add-ons, debrid services, usenet, your own media servers and network shares, or live TV playlists. Use only sources you are allowed to access.

### Can I use my Stremio add-ons?

Yes. VortX works with Stremio-compatible add-ons: install them by their manifest URL. You can also connect a Stremio account to bring in your add-ons, library and watch history. That is optional and separate from your VortX account.

### Which Apple TV app do I want, VortX or VortX Lite?

VortX if you want torrents, usenet from your own news servers, or the Top Shelf. VortX Lite if you only play direct links and debrid sources and want the app never to open a peer-to-peer connection. They are separate apps, and installing one does not replace the other. See **[VortX and VortX Lite](VortX-and-VortX-Lite)**.

### What changes when I play a torrent?

Your device joins a swarm of other peers, and they can see your IP address. Direct links and debrid sources are ordinary HTTPS downloads and do not join a swarm. If you would rather not use torrents at all, turn on **Direct Links Only** in Settings, or use VortX Lite on Apple TV.

### Do my profiles and progress sync between devices?

Yes. Sign in with the same VortX account on each device and your profiles, settings, library and watch progress follow you. Settings that only make sense on one device, and sign-ins for local things such as network shares, stay on that device. On Android TV you can sign in on the TV itself or scan a QR code with your phone.

### How do I get HDR and Dolby Vision on Apple TV?

In the Apple TV's own Settings, go to **Video and Audio > Match Content** and turn on **Match Dynamic Range**, and **Match Frame Rate** for smooth 24p film. VortX can then switch your TV into the right mode. What you get also depends on the source, the player engine you pick in **Settings > Playback > Player engine**, and your TV.

### Do all the apps work the same?

They share the same account, the same engine and the same overall design, so your catalogs, library and Continue Watching line up. Some features depend on the device, its operating system or the player, and the Android app is newer than the Apple apps, so some features reach it later. **[Features](Features)** notes where something is limited to certain devices.

### Is there an Android app?

Yes, for phones, tablets and Android TV, on Android 8.0 or later. There are two builds, the mpv build and the Media3 build, and each includes the phone, tablet and TV versions. See **[Installing on Android](Installing-on-Android)**.

### What about Windows, Linux, LG and Samsung TVs?

They are in development and are not part of the current release. Follow the **[Roadmap](Roadmap)** for updates.

### Where do I report a bug or suggest a feature?

Report bugs in [Issues](https://github.com/VortXTV/VortX/issues), with your device, the version and build from Settings, what you did, and a diagnostic export you have checked for private details. Suggest ideas in [Discussions](https://github.com/VortXTV/VortX/discussions). Report security problems through [private vulnerability reporting](https://github.com/VortXTV/VortX/security/advisories/new), not a public issue.

### Is VortX affiliated with Stremio?

No. VortX is an independent project. It is not affiliated with or endorsed by Stremio, Apple, Google or any content provider. All names and trademarks belong to their owners.
