# Troubleshooting

**[Fix playback and sync](https://vortx.tv/docs/troubleshooting)** · [Top Shelf](https://vortx.tv/docs/top-shelf) · [Party chat](https://vortx.tv/docs/party-chat) · [Ask on Discord](https://discord.gg/p4cyzFYfNm)

Include your device, version, build number and the last step that worked. [Remove private details](https://vortx.tv/docs/support) before sharing a screenshot.

Before you try anything drastic, one rule: **do not delete the app, reset your account, clear the app's storage or remove Keychain items just to get past an error.** That can lose data kept only on the device, and a recovery tool cannot bring back a key that is already gone. Export a diagnostic log first. The repository's [Help and diagnostics](https://github.com/VortXTV/VortX/blob/main/docs/SUPPORT.md) guide explains how on each device.

### A new version does not seem to install

- Open Settings in VortX and check the version and build against the release you downloaded.
- Make sure you installed the same app you had before. On Apple TV, VortX and VortX Lite are separate apps, so installing one does not update the other. On Android, update with the same build, mpv or Media3.
- On iPhone, iPad and Apple TV, sign with the same tool and the same Apple ID as before. A different signing identity can make the system treat VortX as a different app.
- If it still will not take, open an [issue](https://github.com/VortXTV/VortX/issues) with what you tried, rather than deleting the app first.

### The Android APK will not install

Android blocks installs from unknown sources until you allow them. When the install prompt appears, allow installs for the app you are installing from, such as your browser or file manager, then try again. See **[Installing on Android](Installing-on-Android)**.

If Android refuses an **update**, write down the exact message and include it in an [issue](https://github.com/VortXTV/VortX/issues). Do not uninstall to get around it, because that removes anything kept only on the device.

### The app stopped opening after about a week

An app signed with a free Apple ID runs for 7 days. Sign it again with the same tool and the same Apple ID and it opens again. A paid Apple Developer account lasts a year. See **[Installing](Installing)**.

### macOS will not open VortX, or keeps asking about the Keychain

The first time, use **System Settings > Privacy & Security > Open Anyway**, or the Terminal command on **[Install on Mac](Install-on-Mac)**. After an update, macOS may ask whether VortX can use its saved Keychain items. Allow a prompt you expect that names VortX. If the prompts keep coming back or access is denied, report it with your version and build, and do not delete the Keychain items.

### Profiles will not open, or sync seems stuck

- Open **Tools** on the profile picker. From there you can export diagnostics, download an encrypted backup, and prepare or restore a repaired copy.
- In Settings, **VortX account & sync** shows the last successful sync and offers **Sync now**.
- A local save is not the same as a finished sync. If another device still opens your profiles, note when it last synced, and do not reset it to make the devices match.
- Then open an [issue](https://github.com/VortXTV/VortX/issues) with the exact message, when it appears, and a diagnostic export you have checked for private details.

### A stream will not start

- **Try another source.** Press Back to the source list and pick a different one. A debrid link may have expired, or the file may not be cached.
- **Give slow add-ons a moment.** Some add-ons take a while to answer. Results appear as they arrive.
- **Torrents:** a swarm with few or no reachable peers can take a long time or not start at all. Another source is usually the quicker fix.
- **Change the player engine.** On Apple, if a stream will not start, choose **Always libmpv** under **Settings > Playback > Player engine**, or pick an engine for that one source.

### Torrents do not play at all

- On **VortX Lite**, or with **Direct Links Only** turned on, torrents are off by design. Direct links and debrid sources still play.
- On Apple TV, use **Restart App** in Settings, which closes VortX and its built-in streaming server cleanly, then open VortX again from the Home Screen. You can also close it from the app switcher.

### HDR or Dolby Vision does not show up on Apple TV

In the Apple TV's own Settings, go to **Video and Audio > Match Content** and turn on **Match Dynamic Range**. VortX can only switch your TV into HDR or Dolby Vision when the system allows it. The result also depends on the source, the player engine and your TV.

### Playback stalls or stutters

Try another source from the source list or the in-player source switcher. A slow network or a busy host is the usual cause. On Apple TV, turn on **Match Frame Rate** in the Apple TV's Settings and in VortX's Settings for smooth 24p film. If one particular source keeps stalling, include it in your report, without the private link.

### A downloaded title will not play on Apple TV

tvOS can clear app storage when it runs short of space, so a download on Apple TV is not guaranteed to stay. Download it again, or stream it instead.

### Still stuck?

Open an [issue](https://github.com/VortXTV/VortX/issues) with your device, the version and build from Settings, what you were doing, and a diagnostic export you have checked for private details. Never post passwords, tokens, private source links, backup files or encryption keys.
