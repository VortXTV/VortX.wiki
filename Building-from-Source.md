# Building from Source

## Contributor engine kit

[Request access in discussion #335](https://github.com/orgs/VortXTV/discussions/335). Describe the platform and the change you want to test. Once approved, use the kit for the app revision in your invitation and follow its setup instructions. Keep kit files out of commits and issue attachments. The kit provides a limited environment for contributions. Production credentials and private source stay separate.

Questions about a contribution are welcome on [Discord](https://discord.gg/p4cyzFYfNm).

The build guide lives in the repository: **[Build and source boundaries](https://github.com/VortXTV/VortX/blob/main/docs/BUILDING.md)**. This page is a short summary for contributors.

## What the public code covers

The [public repository](https://github.com/VortXTV/VortX) holds the app code for Apple TV, iPhone, iPad, Mac and Android, the browser client, documentation and tests. The VortX engine (accounts, sync, add-ons and streaming) that ships in the release packages is not part of the public repository, so **a complete shipping build is not possible from a public clone alone**.

If you just want to use VortX, install the official packages instead: **[iPhone, iPad and Apple TV](Installing)**, **[Mac](Install-on-Mac)** or **[Android](Installing-on-Android)**.

## What you can do as a contributor

- Read and review the app code, documentation and policies.
- Run the checks and fixture tests that do not need the engine.
- Fix a bug or improve the app code, and open a pull request.

## Where to find the details

- **Apple:** the project is described in `app/project.yml` and generated with [XcodeGen](https://github.com/yonaskolb/XcodeGen). BUILDING.md explains how the release project is generated, and the release workflow in `.github/workflows/` has the exact steps for each source revision.
- **Android:** the Gradle project is under `android/`, with two builds, mpv and Media3, that each include the phone, tablet and TV interfaces. The Android workflows in `.github/workflows/` list the toolchain and commands, and BUILDING.md covers the checks you can run without the engine.
- **Browser client:** see [webapp/README.md](https://github.com/VortXTV/VortX/blob/main/webapp/README.md).

## Before you contribute

- Read [CONTRIBUTING.md](https://github.com/VortXTV/VortX/blob/main/CONTRIBUTING.md). Contributions need the [CLA](https://github.com/VortXTV/VortX/blob/main/CLA.md).
- Install the repository's git hooks with `scripts/install-git-hooks.sh`, and keep them on when you push.
- Keep credentials, private links, raw logs and generated build files out of your commits.
- Keep changes focused, and say which checks you ran.

## Checking a release

Each release includes SHA-256 checksums and a CI provenance file that links each package to its source and build run. See the [releases page](https://github.com/VortXTV/VortX/releases).
