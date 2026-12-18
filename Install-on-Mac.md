# Install on Mac

[Mac setup](https://vortx.tv/docs/mac) · [Update an existing copy](https://vortx.tv/docs/updates) · [Discord](https://discord.gg/p4cyzFYfNm)

The Mac app comes as a `.dmg` file on the **[Build 307 release](https://github.com/VortXTV/VortX/releases/tag/v0.5.8-beta.3)**. It runs on Macs with Apple silicon and macOS 14 or later. Unlike the iPhone, iPad and Apple TV apps, you do not need to sign it yourself or use an Apple ID, and it does not expire.

> **Installing on something else?** See **[Installing on iPhone, iPad and Apple TV](Installing)** or **[Installing on Android](Installing-on-Android)**.

## Why macOS shows a warning

VortX is handed out here on GitHub, not through the Mac App Store. The Mac app has an ad hoc signature and is not notarized by Apple, so the first time you open it, macOS says it could not verify the app. That means Apple does not know who signed it.

Each release lists SHA-256 checksums and a CI provenance file that records the source and the build run behind each package, so you can check that your download matches what was published.

## Steps

1. Download the [Beta 3 DMG](https://github.com/VortXTV/VortX/releases/download/v0.5.8-beta.3/VortX-macOS-v0.5.8-beta.3-ci.dmg) for Apple silicon, or choose another build from [Releases](https://github.com/VortXTV/VortX/releases).
2. Compare the DMG’s SHA-256 with the entry in [SHA256SUMS.txt](https://github.com/VortXTV/VortX/releases/download/v0.5.8-beta.3/SHA256SUMS.txt) for this build. Stop if the values differ or if macOS reports malware or a damaged app. Open the verified `.dmg` and drag **VortX** into your **Applications** folder. Run the copy in Applications, not the one inside the disk image.
3. Open VortX. If macOS blocks it, use one of these two ways:

   **Option A, System Settings**
   - Open VortX once so the warning appears, then click **Done**.
   - Open **System Settings > Privacy & Security**, scroll down, and click **Open Anyway** next to the message about VortX.
   - Confirm with Touch ID or your password. VortX opens.

   **Option B, Terminal**
   ```sh
   xattr -dr com.apple.quarantine /Applications/VortX.app
   ```
   Then open VortX as usual. Only run this for the official VortX app you downloaded on purpose. It clears the download flag on that copy. It does not notarize the app or prove that it is safe.

4. From then on, VortX opens like any other app.

There is no need to turn off any macOS security settings to run VortX, so please do not.

## Updating

Download the new `.dmg` and replace the app in Applications. You may need **Open Anyway** or the Terminal command again for the new copy.

After an update, macOS may ask whether VortX can use the items it saved in your Keychain, because the new copy carries a new ad hoc signature. Allow a prompt you expect that names VortX. If the prompts keep coming back or access is denied, report it with your version and build. Do not delete Keychain items to make the prompt go away.

## Good to know

- **Torrents work on the Mac.** The Mac app includes the built-in streaming server. If you only use direct links and debrid, turn on **Direct Links Only** in Settings.
- **Choose where downloads go.** You can save new downloads to a folder of your choice, including one on a connected drive.
- **AetherEngine** is one of the player engines you can choose on a Mac with macOS 15 or later.

Something not working? See **[Troubleshooting](Troubleshooting)**.
