# Installing on iPhone, iPad and Apple TV

**Beta 3 · Build 307** · [iOS IPA](https://github.com/VortXTV/VortX/releases/download/v0.5.8-beta.3/VortX-iOS-v0.5.8-beta.3-ci.ipa) · [tvOS Full](https://github.com/VortXTV/VortX/releases/download/v0.5.8-beta.3/VortX-tvOS-v0.5.8-beta.3-ci.ipa) · [tvOS Lite](https://github.com/VortXTV/VortX/releases/download/v0.5.8-beta.3/VortX-tvOS-lite-v0.5.8-beta.3-ci.ipa)

[Install on iPhone & iPad](https://vortx.tv/docs/iphone-ipad) · [Apple TV setup](https://vortx.tv/docs/apple-tv) · [Top Shelf and signing](https://vortx.tv/docs/top-shelf) · [Discord](https://discord.gg/p4cyzFYfNm)

> **On a Mac or an Android device?** They install differently. See **[Install on Mac](Install-on-Mac)** and **[Installing on Android](Installing-on-Android)**.

VortX for iPhone, iPad and Apple TV comes as an `.ipa` file on the **[Build 307 release](https://github.com/VortXTV/VortX/releases/tag/v0.5.8-beta.3)**. VortX is not on the App Store, so the IPA is unsigned and you sign it yourself with a sideloading tool. No jailbreak is needed.

Download only from the [official releases page](https://github.com/VortXTV/VortX/releases). If you want a particular beta, open that release's own page and use the files listed there.

## 1. Pick your file

| Device | File | Needs |
|---|---|---|
| iPhone and iPad | `VortX-iOS-v<version>-ci.ipa` | iOS or iPadOS 16 or later |
| Apple TV, VortX | `VortX-tvOS-v<version>-ci.ipa` | tvOS 18 or later |
| Apple TV, VortX Lite | `VortX-tvOS-lite-v<version>-ci.ipa` | tvOS 18 or later |

For Beta 3, the iPhone and iPad file is `VortX-iOS-v0.5.8-beta.3-ci.ipa`. One IPA covers both iPhone and iPad. Not sure which Apple TV app you want? See **[VortX and VortX Lite](VortX-and-VortX-Lite)**.

## 2. Know how long an install lasts

Apple only runs apps signed by an identity it trusts, and what you sign with decides how long the install lasts.

| You sign with | The install lasts |
|---|---|
| A free Apple ID | 7 days, then you sign it again |
| A paid Apple Developer account | 1 year |
| A signing service | Depends on the service |

## 3. Sign and install

Common tools include [Sideloadly](https://sideloadly.io/), [AltStore](https://altstore.io/), [SideStore](https://sidestore.io/) and signing services such as [Signulous](https://www.signulous.com/). They are independent services, not part of VortX. Which devices they support, how often they need renewing and their terms all vary, so follow each tool's current instructions.

The steps are much the same with any of them:

1. Download the IPA for your device.
2. Add the IPA to your signing tool and sign it with your Apple ID, developer account or signing service.
3. Install it on your device, following the tool's steps for pairing and trusting the device.
4. On iPhone and iPad, the first time you use a free Apple ID you may need to trust it: **Settings > General > VPN & Device Management**, tap your Apple ID, then **Trust**.
5. Open VortX.

### Updates through AltStore or SideStore

On iPhone and iPad, you can add the VortX source to AltStore or SideStore:

```
https://vortx.tv/altstore.json
```

VortX then shows an update button in AltStore or SideStore when a new release is out. AltStore and SideStore do not install apps on Apple TV.

## After installing

- Open Settings in VortX and check that the version and build match the release you downloaded.
- Sign in with your VortX account, or set up on the device, then add your add-ons and services. VortX comes with no content.
- Each release lists SHA-256 checksums and a CI provenance file, so you can check that your download matches what was published.

## Updating

- **Install the new IPA over the old one**, using the same app (VortX or VortX Lite) and the same signing identity, meaning the same tool and the same Apple ID.
- **Do not delete the app just to update.** Deleting it removes anything kept only on the device.
- If the app still opens, export a backup first from **Settings > Backup & Restore**.
- Signing with a different identity can make iOS or tvOS treat VortX as a different app, or stop it from reaching data it saved before, such as saved sign-ins. No signing method promises that everything kept on the device survives a change of identity. Your VortX account data syncs back once you sign in.
- VortX and VortX Lite are separate apps, so installing one does not update the other.

If an update does not seem to take, check the version in Settings, then see **[Troubleshooting](Troubleshooting)** before deleting anything.

Something not working? See **[Troubleshooting](Troubleshooting)**.
