[Check the available builds on GitHub](https://github.com/VortXTV/VortX/releases/tag/v0.5.8-beta.3) · [All versions](Changelog)

**[Join the VortX Discord](https://discord.gg/p4cyzFYfNm)** · [Read the guide](https://vortx.tv/docs/) · [Get help](https://github.com/VortXTV/VortX/blob/v0.5.8-beta.3/docs/SUPPORT.md)

# VortX 0.5.8 Beta 3 (Build 307)

<!-- vortx-distribution: incremental-beta -->
<!-- vortx-build: 307 -->

**For Apple TV, iPhone, iPad, Mac and Android phones, tablets and TVs.** The release notes and source archives appear first. The Apple and Android packages appear under **Assets** as each platform finishes its checks. If your file is missing, keep your current version until it appears.

VortX can now start loading the next episode **with six minutes left**. On compatible sources it reads the beginning of the video while you finish watching, so the player has something ready when you press **Next**.

This beta also fixes a case where Next never opened the episode, makes Skip Intro respond to the current episode’s timing, and gives the controls more room on smaller screens.

**Android remains a technical preview.** The two Android editions use different players. The browser and separate desktop player follow their own release schedules.

### Jump to a section

[New](#new) · [Fixed](#fixed) · [Changed](#changed) · [Watch Party](#watch-party) · [Next episode](#next-episode) · [Sources](#sources) · [Player](#player) · [Subtitles and sound](#subtitles-and-sound) · [Home and Library](#home-and-library) · [Live TV](#live-tv) · [Settings and profiles](#settings-and-profiles) · [Add-ons and Usenet](#add-ons-and-usenet) · [Media servers and shared folders](#media-servers-and-shared-folders) · [Downloads](#downloads) · [Accounts and backups](#accounts-and-backups) · [Casting](#casting) · [Privacy and shared devices](#privacy-and-shared-devices) · [Features in testing](#features-in-testing) · [Performance](#performance) · [For contributors](#for-contributors) · [What to test](#what-to-test) · [Install](#install)

## New

- **Get the next episode ready.** VortX can prepare one matching video ahead of time. Both a manual Next and automatic advance can reuse the opening.
- **Control the TV from a paired phone.** A host who approves phone controls can use the phone to see the current playback state and choose from the tracks offered by a compatible TV. Chat-only guests stay in chat.
- **Keep the right version of a film.** When a server offers several cuts, the version you chose matters for playback, progress and downloads. Offline saving requires permission and a single original file.
- **Recover an interrupted peer download on Android.** Choose the same source and confirm it again. VortX can reuse the part already saved if it can verify the file.

## Fixed

- Pressing **Play Next** just as the countdown finished could throw away an already prepared video. Both actions now use the same pending switch when the episode and source still match.
- Fixed a crash when opening the player on Apple TV. Profile loading does less work, and the original launch animation is back. The Home banner can appear as soon as your profile is ready, without moving down to another row.
- The Home screen can recover when Continue Watching is still waiting for your profile settings. You no longer need to switch tabs to trigger another check.
- Next could get stuck after a slow add-on missed a refresh. A partial reply could make VortX forget which release was playing. The current source now stays available for matching even if its row temporarily disappears.
- A visible **Skip Intro** action could fail to seek. The player checks the current file’s latest timing when you press it. You can tap straight away. On iPhone, iPad and Mac, the whole rounded button accepts a press, including the space around the label. On Mac, the button stays in place as you move the pointer and the controls appear.
- Finishing an older episode could remove a later, unfinished episode from Continue Watching.
- A late subtitle download, cancelled track change or failed file switch could leave captions from the wrong selection.
- A failed catalogue could hide useful rows. Retry the failed request while keeping the rest of the screen.
- Apple TV could lose a Top Shelf title when its artwork disappeared. Eligible titles can use replacement artwork.
- A phone waiting for the TV to answer could lose its chat when a track choice expired. That request can now expire on its own.

## Changed

- Selected tabs and primary actions such as **Play** and **Skip Intro** have a stronger profile-colour fill. Source rows, episode cards and player controls have more contrast against bright scenes. On iPhone, the source menus and Download use one glass background.
- Source progress updates separately from the scrolling list, reducing the work needed as results arrive.
- The player spreads the controls across the available width. Compact layouts use icons so longer labels and extra party controls have room.
- Menus, buttons and panels use lighter glass with a small shadow. Party chat takes its stronger tint from the profile colour. The message field, Send and chat controls have a little more contrast.
- Source results can appear before optional badges finish loading. Background results have to match the current choice before they can affect automatic playback.
- The player keeps startup separate from later buffering. This helps distinguish a slow opening from a pause halfway through a video when you report an issue.

## Watch Party

**Joining an existing party.** Build 307 keeps compatibility with rooms from Builds 305 and 306. The host can return from a brief interruption without extending the room’s original expiry. A room the host ended stays closed.

**Using a phone.** Open Watch Party on the TV and use the phone pairing option. Approve the phone for the access you want. If it says **Chat only**, that phone can send messages. Controlling the player requires the host’s approval. Available audio and subtitle choices depend on the current player and file.

If the phone sleeps, unlock it and return to the same tab. VortX reconnects to the approved room and checks what happened to an interrupted command. The phone clears visible messages and drafts on lock. If you see **delivery unconfirmed**, check the conversation before sending again. VortX won’t resend the message for you.

On a private phone, select **Recover chat if this tab reloads** when pairing. This optional setting can restore chat once within an hour, while the room is open and your approval still applies. It requires browser storage. Messages, drafts and playback controls are excluded. Scan again to restore controls or if recovery is unavailable.

You can close the chat sidebar without leaving the party. Its controls appear during a party. You can also turn Watch Party off in Settings.

## Next episode

### What happens in the last six minutes

1. VortX can look for the next episode earlier in the current one. It looks for a match from the add-on and release you are watching, including the episode number, picture quality and cache status.
2. With six minutes or less left, an eligible player can open that link and read up to 8 MiB from the beginning and 1 MiB from the end for the file index. The current episode keeps playing.
3. When you advance, VortX can use those bytes and continue reading the rest on demand. It checks that the file still matches. If the link has changed or the opening is incomplete, the player can open the original source normally.
4. Changing the selection or leaving playback retires preparation for that file. A source with a conflicting episode, release or quality goes back to selection instead of silently replacing your choice.

**If you use a debrid service**, opening a link from an add-on such as AIOStreams can put the next file in your account, even if you stop watching before the credits. Moving around a list does not start a video preload.

### Where it works

- On Apple devices, compatible progressive files can use the prepared opening with mpv or Aether. AVPlayer can use it on the supported local MKV conversion path.
- On Android, background loading requires eligible automatic playback and an unmetered connection. Pressing **Next** yourself also checks the last source that actually played before choosing one for you.
- Live channels, raw peer streams, offline files and some authenticated or separate-audio sources take their normal path. A server that cannot confirm the requested range may still need to open the file from scratch.

Pressing Next early still works. If the opening has not arrived, playback can take longer. A slow service, an expired link or a release that has no matching next episode can still make a difference.

## Sources

- **Android.** Leaving the source list as soon as a playable match arrives no longer turns a late result into a failed request.
- If the server can’t verify a source, VortX tells you when to choose another. A temporary failure can be retried without sending duplicate file requests.
- **Browse your cloud.** On Apple and Android, load older Real-Debrid transfers and open Premiumize folders. If the next page fails, keep browsing the files already loaded and retry in place. On TV, the remote follows the first new file or the folder you just left.
- **Singularity.** Apple now shares only torrent hashes and their playback details with the Source Index. Direct links and NZBs stay out of those contributions. An empty results page can still lead to a playable match on the next page.
- **Compare copies.** Results with a verified file in common can be grouped while their alternative routes stay accessible. A similar filename alone is insufficient.
- **Pick a source while results arrive.** A late result should respect the source you chose. VortX also checks which account and file an availability result belongs to before renewing a link.
- **See what can play.** An unavailable archive entry stays out of automatic selection. A playable file beside it remains selectable.
- **Understand availability.** Old provider observations lose their influence when an account or permission changes. An unknown result stays distinct from a confirmed miss.

## Player

### Skip Intro, recaps and credits

Intro and Recap can have different times in every episode. The player uses the current episode’s markers, even if the previous episode had a longer recap. If there is no matching marker, VortX leaves the video alone.

A marked scene inside the credits interrupts automatic skipping and completion. You can still use the manual action when it is available. Cancelling a next-episode prompt lets you keep watching the credits.

### Picture and controls

- Apple devices find the nearest preview more quickly when you scrub through a gap in a thumbnail sheet. Invalid times no longer jump to the first thumbnail or interrupt playback.
- Apple players keep small, valid colour thumbnails on the timeline and skip extra image checks on larger frames.
- On Apple and Android, rapid forward and rewind presses add up even while the picture catches up. Cast controls also keep track of the last jump you requested.
- When you jump during resume, the Apple player waits for the new position before saving it. Pausing or leaving straight away keeps your previous progress. Apple TV also discards a delayed scrub if the episode changed in the meantime.
- Skip and Watch Party follow the position the Apple player accepts during resume. If you press forward 10 seconds while a resume to 0:55 is pending, both use 1:05 even if the last frame still shows 0:40.
- Android waits for the new position before saving it. A late update from the old position can no longer undo a rewind after casting.
- Apple TV keeps Watch Party in the player controls. On touch devices, the layout gives transport actions and the lower row of icons separate space.
- On supported touch surfaces you can pinch to change the picture without scaling the captions and controls with it.
- Player information distinguishes the file’s description from what the player can confirm about the picture and audio output. An unverified display mode can remain unknown.

## Subtitles and sound

- **Apple TV** adds a second subtitle picker on supported playback paths. If a track change fails, the previous confirmed selection can stay in place.
- **Automatic track selection** can take account of the chosen audio language, hearing-impaired and SDH labels, and a track marked as the default.
- **Subtitle placement** can move text away from visible player controls. Captions with authored positions, overlapping dialogue or images may keep their original placement.
- **Sidecar files** follow the selected video and language. A late reply from a previous episode should no longer replace the current subtitle.
- **Android** can read separate language classes in supported text-based SAMI subtitles. Some older encodings and bitmap formats need a different track.

## Home and Library

- Continue Watching keeps a later unfinished episode when you finish an earlier one. Apple compares watch times across time zones. Android drops late results from a disconnected account or a previous profile.
- Home spends less time matching episodes to artwork and watch history in large libraries.
- Library-only and spoiler preferences follow the active profile more consistently. Android TV can conceal episode details until you choose to see them.
- A failed catalogue can be retried independently. Smart collection previews can keep their existing matches while a failed request is retried.
- On Apple, choose **Group films by series** to bring sequels together in your Library. VortX uses collection information from Details so unrelated films with similar titles stay separate.
- TV navigation is more likely to return to the item you were using after a library change.

### Apple TV Top Shelf

Use the **Full tvOS** app. Put VortX in the first row of the Apple TV Home Screen, open a profile with an unfinished title and go to **Settings → Appearance & Navigation**. Choose **Show** for **Continue Watching on the TV Home screen**, then select **Refresh TV Home screen**. Return Home and highlight VortX.

PIN-protected profiles stay hidden unless you also choose **Show** for **Show this profile on the TV Home screen**. Anyone at the TV can then see that shelf without entering the PIN.

**Known issue.** Top Shelf can still be blank after a restart or sync, even when VortX has titles to show. We’ve reproduced this on Apple TV Full. Some signing services also change how the extension shares data with the app. Playback inside VortX works independently. Lite has no Top Shelf extension.

## Live TV

- **Retry playlist removal.** If the service doesn’t confirm removal on Apple devices, open Live TV settings from Main and choose **Retry removal**. Apple and Android check for a new installation using that same playlist before trying again.
- Opening a channel and then backing out before it plays should leave your last station alone. History updates after playback starts.
- A failed programme guide can try again on the next eligible refresh. A guide can refresh sooner when the last listed programme has ended.
- Restarting a programme depends on the provider offering an eligible replay for that time.

## Settings and profiles

- The current profile colour carries through to chat. Chat fields and actions are easier to distinguish from the panel behind them.
- Search in Apple TV Settings can take an eligible profile to the Top Shelf controls.
- Changing profiles retires work that still belongs to the previous viewer, including pending source and track requests.

## Add-ons and Usenet

- On Apple, slow checks for the local Usenet service share one 1.5-second startup window. A shorter playback timeout still takes priority.
- Service choices follow the specific add-on installation. Two copies of an add-on may have different permissions.
- An eligible saved server list can use a backup after the required primary servers confirm the requested articles are missing. A timeout alone is insufficient.
- If offered, **Use saved server limits on next launch** applies to that profile and server list. Reopen the app within 12 hours. Metered and blocked servers stay out of automatic use. Unsupported lists can still pause.
- A retry shares the original wait limit. An older reply should no longer overwrite a newer result you already accepted.

## Media servers and shared folders

- VortX uses Jellyfin’s current library routes and can fall back to the older routes when the server needs them.
- On Apple and Android devices you can browse server titles on Home while posters load. Turn off **Look up server posters on Home** in Media Servers to keep the titles without those lookups. A title that looks like a private filename or credential can appear as its IMDb ID.
- VortX can look beyond the first page of episodes on Plex, Emby and Jellyfin. Very large or slow libraries still have a request limit.
- Choose a specific version when the server offers more than one. On Android, if Jellyfin and Trakt disagree about your progress, VortX can suggest your previous choice for that cut after checking both services again. You choose where to resume.
- An optional Jellyfin action can reconcile the watched mark for a selected file without replacing its seek position.
- An eligible viewer on Apple TV can choose whether to remember a paired Nextcloud connection and revoke it later. By default the connection lasts for the session.

## Downloads

**Repair a local Usenet download.** Where the repair option is available on Mac, iPhone, iPad and Android, choose the damaged MP4 or MKV at its original length. Supply the original video’s SHA-256 and matching PAR2 files. A supported file picker accepts up to 32 files from one set, totalling up to 512 MiB. Include the recovery volumes if the index alone has no repair data.

Repair requires a verified opening and confirmed missing parts. Keep the app open with at least twice the video’s size free. Your saved storage limit applies (2 GiB by default, up to 16 GiB). VortX checks the repaired file before offering it for export. Cancelling or losing access leaves the original in place. Files inside split archives are unsupported.

**Android peer downloads.** If you paused a download or it stopped with an error, choose the same episode and source, then choose Check and resume. The app checks your profile, file and saved bytes before contacting peers. On this device, the main account’s owner and shared adult profiles can also do this after reopening VortX when the app saved a checkpoint. Opening the app alone won’t restart the transfer. If the file or profile changed, Start over makes a new copy and leaves the old one in Downloads.

**Direct downloads.** A resumed transfer has to match the original file and requested range. On Android, if the server rejects a saved position and the file size was unknown, VortX tries once from the beginning. It checks for sign-in pages, playlists and mismatched bytes before replacing the saved part. A replacement for a failed direct download still requires your confirmation. VortX also checks available space before writing.

**Offline captions.** On Android, save a supported plain-text caption with a completed, verified media-server original and reopen it with that copy.

## Accounts and backups

- Apple and Android can warn you when your playback position may not have been saved. VortX can try again as playback continues.
- A profile change or revoked permission should no longer bring a private list back through a delayed response.
- If Stremio connects while another backup is running on Apple, the import now has extra time to save your add-ons after that backup finishes. If the connection is saved but the library is pending, let sync finish and choose **Refresh Stremio import**. There is no need to reconnect just to retry the import.

## Casting

On iPhone, iPad and Android, Google Cast now identifies series as TV programmes and sends the season and episode when available. Specials keep their season zero. If a catalogue name is missing, the receiver shows VortX so a private filename or an add-on description stays off the TV.

Apple and Android now check the device you pick before sending a video. If you switch to an audio-only speaker while a previous choice is still connecting, VortX cancels the unsent request. Confirmed playback stays under your control.

A compatible public WebVTT subtitle can travel with a cast. On Apple, preview a supported public SRT or WebVTT file and choose **Play in Infuse** within 10 minutes. The receiving player decides which tracks it displays. Some files still need a different source or a compatible receiver. Live transcoding on the phone remains unavailable.

## Privacy and shared devices

A room invitation, phone approval and permission to control playback serve different purposes. Revoking a phone’s access stops it from resuming that session. A track request expires when the active player or selection changes. You can leave a phone in chat-only mode.

When reporting a problem, remove account details, private add-on links, invitations and pairing codes from screenshots and logs.

## Features in testing

Look for availability on your device. Some controls depend on your player, server and the selected file. In particular, the saved-server option applies only to supported lists, and local file repair has size and format limits. Browser features and the separate desktop player are released independently.

## Performance

VortX uses less temporary memory when it checks large replies from add-ons. It also reuses library information while updating your watch history, so long lists take less work to process.

We tested the Mac player with generated video and a local server. The times below run from the player switching episodes to the first frame of the next file. Each row shows the median of three runs with mpv.

| When playback switched | Open at the switch | Prepare in advance |
| --- | ---: | ---: |
| Next near the end of an episode | 673 ms | 32 ms |
| Automatic advance at the end | 668 ms | 16 ms |

We also deliberately slowed the server down. In one full six-minute comparison, the first new picture appeared **8.40 seconds** after the episode ended when opening on demand, and **86 ms** after the end with the next file ready.

These figures describe the test setup. The device, provider, file and player all affect the result. If VortX cannot verify that the file still matches, it opens a fresh copy.

## For contributors

[Contributor guide](https://github.com/VortXTV/VortX/blob/v0.5.8-beta.3/docs/CONTRIBUTOR-ENGINE.md) · [Request access](https://github.com/orgs/VortXTV/discussions/335)

The guide covers local builds with the compiled contributor kit, what to include in a report and how to submit a change. Always use the kit listed for the revision you are building.

## What to test

- **Watching a series.** Let one episode advance on its own and try Next manually on another. If there is a pause or a different release opens, tell us the device, player, episode and approximate wait.
- **Skipping an intro.** If a visible button does nothing, include the playback time and whether a recap came first.
- **Apple TV.** Tell us which signer you used, which app edition you installed and what the Top Shelf status says.
- **Phone chat.** If you need to scan again after unlocking, mention the phone, browser and whether you joined with controls or chat only.

[Share feedback on Discord](https://discord.gg/p4cyzFYfNm) · [Report a problem on GitHub](https://github.com/VortXTV/VortX/issues/new/choose)

## Install

Download the file for your device from **Assets**. Keep the same edition and signing identity when updating. [Installation guide](https://github.com/VortXTV/VortX/blob/v0.5.8-beta.3/docs/INSTALLING.md)

| Device | File | Requirements |
| --- | --- | --- |
| Apple silicon Mac | `VortX-macOS-v0.5.8-beta.3-ci.dmg` | macOS 14 or later. The Mac app is ad hoc signed and has no Apple notarisation. |
| iPhone or iPad | `VortX-iOS-v0.5.8-beta.3-ci.ipa` | iOS or iPadOS 16 or later. Sign the IPA for your device. |
| Apple TV Full | `VortX-tvOS-v0.5.8-beta.3-ci.ipa` | tvOS 18 or later. Includes Top Shelf and the built-in streaming server. |
| Apple TV Lite | `VortX-tvOS-lite-v0.5.8-beta.3-ci.ipa` | tvOS 18 or later. Direct links and debrid sources. |
| Android Full | `VortX-0.5.8-full-mpv-universal.apk` | Android 8 or later. Includes mpv. |
| Android Play | `VortX-0.5.8-play-media3-universal.apk` | Android 8 or later. Uses Media3. |

The Android App Bundle is for distribution. To install directly, choose an APK. The GitHub source archives are for developers.
