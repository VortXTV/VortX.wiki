# FAQ

### It is unsigned. Is that safe?

It is unsigned on purpose. You re-sign it with your own identity, so nothing runs under anyone else's signature. The full source is in the repo and you can build the IPA yourself; each release lists SHA-256 checksums next to the assets, and a verified `-ci` build compiled on GitHub's runners is attached so you can confirm the published binary really comes from this code.

### What does it talk to?

It signs in and syncs through your end-to-end-encrypted VortX account, where the server only ever holds ciphertext, plus the add-ons you have installed and whichever streaming server you point it at. Nothing else. No analytics, no telemetry, no third-party trackers. Your account token is kept in the device's secure storage (the Keychain on Apple), not in plain preferences.

### Does it come with content or add-ons?

No. You sign in with your own account and bring your own add-ons. What you watch, and whether it is legal where you live, is on you.

### Which Apple TV build do I want, VortX or VortX Lite?

VortX if you want torrents. VortX Lite if you only use debrid or direct links and would rather the torrent engine not be present at all. VortX also has a Direct Links Only switch that does the same thing without reinstalling. See **[VortX and VortX Lite](VortX-and-VortX-Lite)** for the comparison.

### Do I need a VPN for torrents?

When you play a torrent your device joins a swarm and your IP is visible to others in it, so many people use a VPN. Debrid and direct links are ordinary HTTPS and carry none of that exposure. If you only ever stream through debrid, the Lite build (or Direct Links Only) removes torrents entirely.

### Why is `server.js` bundled?

The VortX IPAs include the streaming server's own proprietary file so the app works out of the box. It is unmodified and VortX claims no rights to it. VortX Lite omits it entirely. Swapping it for an open-source server is on the [Roadmap](Roadmap).

### Do my profiles and history sync across devices?

Yes. Your profiles, settings, and watch progress sync across your devices through your end-to-end-encrypted VortX account, so the server only ever holds ciphertext. Sign in on each device with the same account and your Continue Watching, resume positions, and profile roster line up. On Android, sign-in and profile sync happen on the phone today and the TV reads that synced state (see **[Installing on Android](Installing-on-Android)**).

### How do I get real HDR and Dolby Vision?

On the Apple TV, turn on Match Dynamic Range under Settings, Video and Audio, Match Content. Then starting HDR or Dolby Vision content switches the HDMI link into that mode and your TV lights its badge. If a Dolby Vision remux ever looks green or purple on your display, turn on the HDR compatibility toggle in the player's Playback panel to tone-map it to clean SDR.

### Do iPhone, iPad, and Mac work like the Apple TV app?

Yes. Apple TV, iPhone, iPad, and Mac are all native on the same Rust engine and the libmpv player, at parity, so your catalogs, library, Continue Watching, and playback behave the same across them.

### Is there an Android app?

Yes, in beta. VortX ships a native Android app as an APK for phones, tablets, and Android TV, on the same engine as the Apple apps. It is a single APK, signed with a debug key for testing. See **[Installing on Android](Installing-on-Android)** for the install and what works on each screen today.

### Is this official or affiliated with Stremio?

No. It is an independent community project, not affiliated with or endorsed by Stremio, Apple, or Google. All names and trademarks belong to their owners.
