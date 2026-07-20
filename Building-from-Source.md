# Building from Source

> **Note:** The playback engines now live in private repositories, and the public build pipeline fetches them at pinned commits with integrity gates rather than building them from scratch here. Some steps below reflect the earlier all-local build; the public [GitHub Actions workflow](https://github.com/VortXTV/VortX/tree/main/.github/workflows) is the current source of truth for how each platform is built. The Android app builds from its own native project.

You need macOS with Xcode, [XcodeGen](https://github.com/yonaskolb/XcodeGen), Node and pnpm (for the iOS web bundle), and Rust nightly with rust-src (for the tvOS engine). MPVKit comes in over Swift Package Manager. Nothing else needs to be installed locally: the fetch script downloads anything it cannot find.

```bash
# 1) Streaming-server deps: NodeMobile (tvOS-enabled build from this repo's vendor
#    release), server.js (from a local desktop app if present, otherwise the public
#    CDN), and the bundled subtitle fallback fonts.
./scripts/fetch-server-deps.sh

# 2) iOS only: build the web bundle
./scripts/build-web.sh

# 3) tvOS only: build the native Rust engine into an xcframework
#    (needs Rust nightly + rust-src)
./scripts/build-core-xcframework.sh

# 4) Generate the project and build (unsigned, for sideloading)
cd app && xcodegen generate

# VortX for Apple TV (with torrents):
xcodebuild -scheme VortXTV        -sdk appletvos -destination 'generic/platform=tvOS' -configuration Release CODE_SIGNING_ALLOWED=NO build
# VortX Lite for Apple TV (no embedded server):
xcodebuild -scheme VortXTVLite    -sdk appletvos -destination 'generic/platform=tvOS' -configuration Release CODE_SIGNING_ALLOWED=NO build
# iPhone and iPad build:
xcodebuild -scheme VortXiOSNative -sdk iphoneos  -destination 'generic/platform=iOS'  -configuration Release CODE_SIGNING_ALLOWED=NO build

# 5) Wrap the built .app into an .ipa
./scripts/repackage-ipa.sh <dir-with-Payload> build/VortX.ipa
```

`server.js` is not committed here because it is the streaming server's own proprietary file. The script prefers a copy from a local desktop install (set `STREMIO_APP` to point at one) and otherwise downloads the standard desktop build from the public CDN, so a fresh clone builds without any local install.

## How the tvOS app fits together

It started out talking to add-ons by hand, which kept getting small things wrong, so it was moved onto a native Rust engine. The engine is built as a static library, packaged as `StremioXCore.xcframework`, and talks to Swift as plain JSON over a C interface (see the `core/` folder). The SwiftUI screens send the engine actions and render whatever state it hands back. There is more in the repo's engine docs.

The iPhone, iPad, and Mac apps are now native on the same Rust engine and libmpv player as the Apple TV app. An earlier iOS build hosted the live web interface in a WKWebView with the streaming server running through nodejs-mobile; the native client has since replaced it.
