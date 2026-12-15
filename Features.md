# Features

**[New in Build 306](https://github.com/VortXTV/VortX/releases/tag/v0.5.8-beta.2)** · [Watch Party](Watch-Party) · [Chat & host controls](https://vortx.tv/docs/party-chat) · [Next episode](https://vortx.tv/docs/next-episode) · [Source badges](https://vortx.tv/docs/source-badges)

[Explore the guide by task](Guide) or [ask the community](https://discord.gg/p4cyzFYfNm).

VortX has native apps made for Apple TV, iPhone, iPad and Mac, and for Android phones, tablets and TVs. All of them run on the VortX engine and share your VortX account. Where a feature is limited to certain devices, it says so.

What you see can depend on your device, its operating system, the player engine, the source and your TV or speakers. The Android app is newer than the Apple apps, so some features reach it later. For release-by-release detail, see the [releases page](https://github.com/VortXTV/VortX/releases).

The screenshots show the Apple TV app. Some screens look a little different in newer releases and on other devices.

## Browsing

![Home](https://raw.githubusercontent.com/VortXTV/VortX/main/docs/screenshots/home.png)

- **A cinematic Home** with Continue Watching, your add-ons' catalogs, featured artwork and trailers. Whichever title you focus on fills the screen with its artwork and details.
- **Arrange Home your way.** Hide and reorder Home sections and catalogs so the rows you use most stay close.
- **For You and Collections.** Set interests per profile for For You rows, build smart collections from rules such as genre, cast, year and rating, and group collections inside each other with their own order and artwork. Compatible collection files can be imported and refreshed.
- **Discover, Library and Search**, with catalog, type, genre and sort filters where the add-on supports them. Filter your saved titles by genre.
- **Surprise me.** Let VortX pick an unwatched title from Home, your Library or a show's episodes, then open it or play it straight away.
- **Quick View** on Mac, iPhone and iPad shows larger artwork, the title logo, key facts, genres, cast and a button to view streams, without leaving the page you are on.
- **Watch Stats** on iPhone, iPad, Mac and Android shows what you have been watching.

![Discover](https://raw.githubusercontent.com/VortXTV/VortX/main/docs/screenshots/discover.png)

![Library](https://raw.githubusercontent.com/VortXTV/VortX/main/docs/screenshots/library.png)

## Title pages

![Detail](https://raw.githubusercontent.com/VortXTV/VortX/main/docs/screenshots/detail.png)

- **Movie and series pages** with cast, ratings, trailers, seasons and episode progress, plus where a title is available to stream.
- **Series open ready to play.** Resume or Play jumps to the right episode, and the episode list opens on the right season.
- **Watched controls** for an episode, a season or a whole series, and progress markers on episodes you have started.
- **Add to Library** from any title page.
- **Play downloaded.** If you have downloaded a movie or episode, play it from its title page, even offline.

## Sources

![Sources](https://raw.githubusercontent.com/VortXTV/VortX/main/docs/screenshots/streams.png)

- **Add-ons by manifest URL.** Install Stremio-compatible add-ons, choose which ones each profile sees and in what order, refresh an add-on's configuration, or change its address. Add-ons you host yourself on your home network, on the same device or on Tailscale work too.
- **Watch Now** ranks every source from every add-on and plays the best one with one press.
- **Quality choices and All sources.** Pick a quality, or open the complete list with resolution, format, HDR, audio, file size and cached status when the provider supplies them.
- **Source filters.** Narrow the list by title match on release names, or narrow what is shown without changing the stream you already picked.
- **Debrid services.** Add your Real-Debrid, AllDebrid, Premiumize or TorBox key in the app.
- **Torrents** through the built-in streaming server, on the apps that include it. On Apple TV that is VortX, not VortX Lite. See **[VortX and VortX Lite](VortX-and-VortX-Lite)**.
- **Usenet** through your own news servers or supported services.
- **Your own media.** Plex, Jellyfin and Emby, plus network shares such as SMB and WebDAV on the device.
- **Live TV you bring.** Add M3U or Xtream playlists with guide data. What works depends on your provider.
- **Play a link.** Paste a direct video link or a magnet link and play it.
- **Direct Links Only** hides torrent sources whenever you want.

## Playback

![Player](https://raw.githubusercontent.com/VortXTV/VortX/main/docs/screenshots/player.png)

- **Choose your player engine on Apple.** Auto is the default and picks for you. You can also choose libmpv, AVPlayer, or AetherEngine on iPhone and iPad with iOS or iPadOS 18, Mac with macOS 15 and Apple TV with tvOS 18. Change it in **Settings > Playback > Player engine**, for one source, or from the player. If AetherEngine cannot play a source, VortX can carry on with its own player at the same position.
- **Two players on Android.** The mpv build plays with mpv and Media3, and the Media3 build with Media3. See **[Installing on Android](Installing-on-Android)**.
- **HDR, Dolby Vision and surround sound** where your device, player, source and TV or speakers support them. On Apple TV, **Match Frame Rate** sends films at their own frame rate, so 24p titles play smoothly.
- **Audio and subtitles.** Pick tracks, set preferred languages, style and time subtitles, and use subtitles from your subtitle add-ons in the built-in players. VortX can line add-on subtitles up with what is playing by itself.
- **Session audio presets.** Normal, Dialogue and Night adjust the sound for the current playback, where the player and audio output support it.
- **Skip intro, recap and credits** when timings or chapters are available, with an optional auto-skip.
- **Next episode, ready.** VortX prepares the next episode in the background.
- **Seek previews** on the scrubber, a playback information overlay, playback speed and aspect controls.
- **Keyboard shortcuts.** Space or K to play or pause, J and L to seek, M to mute, C for subtitles, S to skip, P and N for the previous and next episode, and more.
- **Playback queues and saved playlists.** Add a title to play next or to the end of the queue. Create named playlists that sync with your profile.
- **Artwork while a video opens**, and badges that describe the video and tracks actually playing.
- **Google Cast** on iPhone and iPad, and for compatible sources on Android. **AirPlay** and **Picture-in-Picture** where the player supports them.
- **Seek bar styles.** Fourteen looks for the seek bar on Apple.

## Downloads

- **Download movies and episodes** to watch offline on Apple and Android, and resume them from Continue Watching.
- **Autoplay through downloaded episodes**, including into the next season when that file is downloaded too.
- **Choose a downloads folder on Mac**, including one on a connected drive.
- On Apple TV, the system can clear downloads when it runs short of storage.

## Profiles, accounts and sync

![Profiles](https://raw.githubusercontent.com/VortXTV/VortX/main/docs/screenshots/profiles.png)

- **A VortX account** keeps your profiles, settings and watch progress in step on every device, end-to-end encrypted. Settings that only make sense on one device, and sign-ins for local things such as network shares, stay on that device.
- **Profiles for everyone**, each with its own name, avatar, look, watch history and Continue Watching, an optional PIN, and kids profiles.
- **QR sign-in** on Apple TV and Android TV: scan a code with your phone instead of typing with the remote.
- **Trakt and SIMKL**, kept separate from your VortX account.
- **Import from Stremio.** Bring in your add-ons, library and watch history from a Stremio account. This is optional.
- **The Top Shelf** on Apple TV shows your Continue Watching. This is in VortX, not VortX Lite.

## Backup, recovery and help

- **Backup & Restore** in Settings, with library export and import on iPhone, iPad and Mac, and QR backup and restore through your phone on Apple TV.
- **Tools on the profile picker.** If profiles will not open, download an encrypted backup, prepare a repaired copy, restore after reviewing it, or export diagnostics.
- **Diagnostic export** from Settings, and from the sign-in and profile screens when normal browsing is not available.

## Look and feel

![Settings](https://raw.githubusercontent.com/VortXTV/VortX/main/docs/screenshots/settings.png)

- **Nine accent colours** and a true-black mode on Apple.
- **More than 100 languages**, following your device.
- **Effects controls** for artwork, glass, blur and animation on supported screens.
- **Searchable Settings** on Apple TV, sorted into focused sections.
- **Update notices** when a new release is out.

![Add-ons](https://raw.githubusercontent.com/VortXTV/VortX/main/docs/screenshots/addons.png)

## Coming next

See the **[Roadmap](Roadmap)**.
