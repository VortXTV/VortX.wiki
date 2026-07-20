# Installing on iPhone, iPad, and Apple TV

> **On a Mac or an Android device?** They install differently. The Mac uses a `.dmg` (no re-signing or expiry), and Android uses an APK. See **[Install on Mac](Install-on-Mac)** and **[Installing on Android](Installing-on-Android)**.

The IPAs are attached to the **[latest release](https://github.com/VortXTV/VortX/releases/latest)**. They are unsigned because VortX is open-source and distributed outside the App Store with no Apple Developer ID yet, so you re-sign them yourself with one of the methods below. None require a jailbreak. Any warning you see while sideloading means Apple does not recognize the signature, not that something is wrong: the code is all in [the repo](https://github.com/VortXTV/VortX) and built by a public [GitHub Actions workflow](https://github.com/VortXTV/VortX/tree/main/.github/workflows).

Grab the IPA you need:

- **Apple TV:** choose **VortX** (`VortX-tvOS-x.y.z.ipa`, torrents included) or the smaller **VortX Lite** (`VortX-tvOS-lite-x.y.z.ipa`, debrid and direct links only). See **[VortX and VortX Lite](VortX-and-VortX-Lite)**.
- **iPhone and iPad:** the single iOS IPA covers both.

## The trade-off to understand first

Apple only runs apps signed by a valid identity, and what you sign with decides how long the install lasts:

| You sign with | Install lasts | Cost |
|---|---|---|
| A free Apple ID | 7 days, then re-sign | Free |
| A paid Apple Developer account | 1 year | $99 / year |
| A signing service (Signulous and similar) | 1 year | ~$20 / year per device |

Re-signing never loses your settings or sign-in; only the signature expires.

## Method 1: Signulous (easiest, works for all three devices)

1. Go to [signulous.com](https://www.signulous.com), buy a device registration, and follow their steps to register your iPhone, iPad, or Apple TV (for Apple TV they walk you through finding its UDID).
2. Wait for the registration to process (usually under an hour).
3. Open their upload page, upload the VortX IPA, and it appears in your library.
4. On the device, open the install link they give you and install. On Apple TV this happens over the browser flow they provide.
5. Signed for a year. When a new version ships, upload the new IPA and install over the top.

## Method 2: Sideloadly (free, all three devices)

1. Download [Sideloadly](https://sideloadly.io) on a Mac or Windows PC.
2. **iPhone or iPad:** connect over USB (or enable Wi-Fi sync in Finder/iTunes first and do it wirelessly).
3. **Apple TV:** keep it on the same network. It appears as a network device. On newer tvOS you may need to pair first: on the Apple TV open Settings, Remotes and Devices, Remote App and Devices, and keep that screen open while Sideloadly connects.
4. Drag the IPA into Sideloadly, enter your Apple ID (a throwaway is fine and keeps your main account clean), and press Start.
5. **iPhone and iPad, first time only:** Settings, General, VPN and Device Management, tap your Apple ID, Trust.
6. A free Apple ID runs 7 days; re-run Sideloadly to re-sign. A paid developer account runs a year.

## Method 3: AltStore or SideStore (free, iPhone and iPad only, auto re-sign)

1. Install [AltStore](https://altstore.io) (needs AltServer on a computer on your network) or [SideStore](https://sidestore.io) (no computer needed after setup).
2. Add the IPA through the app.
3. These re-sign automatically in the background, so the 7-day limit takes care of itself as long as the device sees the server periodically.
4. Neither supports Apple TV.

## Method 4: Xcode (free, for developers, all devices)

1. On a Mac with Xcode, open Window, Devices and Simulators. Connect iPhone or iPad over USB; pair the Apple TV over the network (it shows under Discovered with a pairing code).
2. Drag the IPA onto the device, or re-sign with your personal team first using [ios-app-signer](https://dantheman827.github.io/ios-app-signer/) if Xcode refuses the unsigned IPA.
3. Free Apple ID signs 7 days, paid developer account a year.

## After installing

Sign in with your own account and add your own add-ons. Nothing is bundled. Each release also lists SHA-256 checksums next to the assets, so you can confirm the file you downloaded matches what was published.

## Updating

Install the new version's IPA over the old one with the **same method and the same Apple ID**; your sign-in, profiles, and settings carry over.

> **Heads up:** some signing services and sideload flows cache by version. If a new build does not seem to take, delete the app first and reinstall, then confirm the version shown in Settings.

If you switch signing identities, iOS treats it as a different app and you start fresh. You can move between VortX and VortX Lite the same way.

Something not working? See **[Troubleshooting](Troubleshooting)**.
