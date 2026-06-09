# FAQ

**It's unsigned. Is that safe?**
It is unsigned on purpose. You re-sign it with your own identity, so nothing runs under anyone else's signature. The full source is in the repo and you can build the IPA yourself; each release lists SHA-256 checksums next to the assets.

**What does it talk to?**
The Apple TV app talks to Stremio's official API (api.strem.io) to sign in and sync, the add-ons you have installed, and whichever streaming server you point it at. Nothing else. No analytics, no telemetry, no third-party trackers. Your account token is kept in the device Keychain.

**Does it come with content or add-ons?**
No. You sign in with your own Stremio account and bring your own add-ons. What you watch, and whether it is legal where you live, is on you.

**Why is Stremio's `server.js` bundled?**
The released IPAs include Stremio's own streaming server so the app works out of the box the way Stremio's own builds do. It is unmodified and StremioX claims no rights to it. Swapping it for an open-source server is on the roadmap.

**Is this official or affiliated with Stremio?**
No. It is an independent community project, not affiliated with or endorsed by Stremio, Anthropic, or Apple.

**iPhone and iPad behave differently from Apple TV. Why?**
For now, iPhone and iPad host Stremio's live web interface (with a native libmpv player), so a Stremio web update can occasionally disrupt them. A native iOS and iPad client is on the roadmap and removes that dependency.
