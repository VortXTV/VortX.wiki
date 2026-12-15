# VortX and VortX Lite

On Apple TV you can choose between two apps: **VortX** and **VortX Lite**. They look and work the same, use the same VortX account and show the same profiles. The difference is what they can play, plus the Top Shelf.

| | **VortX** | **VortX Lite** |
|---|---|---|
| Download | `VortX-tvOS-v<version>-ci.ipa` | `VortX-tvOS-lite-v<version>-ci.ipa` |
| Needs | tvOS 18 or later | tvOS 18 or later |
| Direct links and debrid sources | Yes | Yes |
| Built-in streaming server | Yes | No |
| Torrents and magnet links | Yes | No |
| Usenet through your own news servers | Yes | No |
| Continue Watching on the Apple TV Top Shelf | Yes | No |
| Direct Links Only | A switch in Settings | Always on |
| Player engine choice, including AetherEngine | Yes | Yes |

For Beta 2, download the [Full IPA](https://github.com/VortXTV/VortX/releases/download/v0.5.8-beta.2/VortX-tvOS-v0.5.8-beta.2-ci.ipa) or [Lite IPA](https://github.com/VortXTV/VortX/releases/download/v0.5.8-beta.2/VortX-tvOS-lite-v0.5.8-beta.2-ci.ipa). If you want [Top Shelf](https://vortx.tv/docs/top-shelf), use Full. The signer must keep the extension and sign both targets with access to the same App Group.

## Which one should I pick?

- **Pick VortX** if you want torrents, usenet from your own news servers, or your Continue Watching on the Top Shelf. This is the right choice for most people.
- **Pick VortX Lite** if you only play direct links and debrid sources, and you would rather the app could never open a peer-to-peer connection.

Not sure? Pick VortX. You can turn torrents off in it at any time with **Direct Links Only**.

## Why VortX Lite exists

When you play a torrent, your Apple TV joins a swarm of other peers, and they can see your IP address. Direct links and debrid sources are ordinary HTTPS downloads and do not join a swarm. VortX Lite leaves out the built-in streaming server completely, so it cannot start a torrent even by accident.

## You can get the same effect in VortX

VortX has a **Direct Links Only** switch in Settings. It hides torrent and magnet sources and turns torrent streaming off. VortX Lite is the same choice made permanent, for people who would rather the feature not be there at all.

A direct link does not by itself guarantee privacy, availability or permission to watch the content.

## Switching between them

VortX and VortX Lite are separate apps on your Apple TV. Installing one does not replace or update the other.

- Everything in your VortX account, such as profiles, library, watch progress and synced settings, shows up in either app after you sign in.
- Settings kept only on the device, and sign-ins for local things such as network shares, do not move across.
- To update, install the newer version of the same app you already have. See **[Installing](Installing#updating)**.

## iPhone, iPad, Mac and Android

The VortX and VortX Lite choice is for Apple TV only.

- **iPhone and iPad** use one app, and **Mac** uses one app. Both include the built-in streaming server and have the **Direct Links Only** switch in Settings.
- **Android** has two builds that differ in the player they use, the mpv build and the Media3 build. See **[Installing on Android](Installing-on-Android)**.

Ready to install? Head to **[Installing on iPhone, iPad and Apple TV](Installing)**.
