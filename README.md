<p align="center">
  <img src="docs/icon/sofadrop-icon-rounded.png" width="110" alt="Sofadrop icon">
</p>

<h1 align="center">Sofadrop</h1>

<p align="center"><b>Movie &amp; TV wallpapers, home screen channels and screensaver for Android TV and Google TV.</b></p>

<p align="center">
  <a href="https://github.com/rfmarcos/sofadrop/releases/latest"><img src="https://img.shields.io/github/v/release/rfmarcos/sofadrop?label=release&amp;logo=github&amp;color=FB8B2F&amp;style=for-the-badge&amp;labelColor=0F0F1F&amp;logoColor=white" alt="Latest release"></a>
  <a href="https://github.com/rfmarcos/sofadrop/releases"><img src="https://img.shields.io/github/downloads/rfmarcos/sofadrop/total?label=downloads&amp;logo=github&amp;color=F76B3B&amp;style=for-the-badge&amp;labelColor=0F0F1F&amp;logoColor=white" alt="Downloads"></a>
  <a href="#-installation"><img src="https://img.shields.io/badge/Downloader-7882519-F44C46?logo=android&amp;style=for-the-badge&amp;labelColor=0F0F1F&amp;logoColor=white" alt="Downloader code 7882519"></a>
  <a href="https://play.google.com/store/apps/details?id=com.rfmarcos.sofadrop"><img src="https://img.shields.io/badge/Google%20Play-get%20it-E33553?logo=googleplay&amp;style=for-the-badge&amp;labelColor=0F0F1F&amp;logoColor=white" alt="Get it on Google Play"></a>
  <a href="https://ko-fi.com/rfmarcos"><img src="https://img.shields.io/badge/support-Ko--fi-C62660?logo=kofi&amp;style=for-the-badge&amp;labelColor=0F0F1F&amp;logoColor=white" alt="Support on Ko-fi"></a>
</p>

Sofadrop is an Android TV and Google TV app that turns your TV's screensaver, home screen channels or the backdrop of a compatible launcher (such as [Projectivy Launcher](https://github.com/spocky/miproja1) or [Monet Launcher](https://github.com/Klevico/Monet-Launcher)) into a rotating showcase of **movies and TV shows** from the lists you choose: what's trending, your Trakt, Simkl or WeTrakr lists, any public Trakt or MDBList list, Stremio/Nuvio catalog add-ons, your own Plex or Jellyfin library… Everything runs **locally on your TV**, with a live preview.

![Fallout on Projectivy's home screen with Sofadrop 16:9 next-episode channel cards, Liquid Glass, Smart framing and redesigned platform logos](docs/images/projectivy_home_en.jpg)

Watch the 1-minute demo on YouTube: **[English](https://www.youtube.com/watch?v=kLd2bOt7i34)** · **[Español](https://www.youtube.com/watch?v=yhAU5KOML9w)**

## What you need

| Mode | Requirements |
|---|---|
| **Device** | Android TV or Google TV with **Android 7.1 or later** (API 25; Fire OS 6+). |
| **Home screen wallpapers** | A [compatible launcher](#compatible-launchers) supporting wallpaper plugins (such as **Projectivy Launcher** or **Monet Launcher**), or [*Save in a folder*](docs/SETTINGS.md#folder) for folder-based launchers (static images only). |
| **Home screen channels** | Any launcher that supports Android TV home screen channels (such as **Projectivy Launcher** or the stock Android TV home screen). |
| **Screensaver** | Works with any launcher. On Android TV, pick Sofadrop in the TV's screensaver settings; on Google TV and Fire TV, [Sofadrop Companion](https://github.com/rfmarcos/sofadrop-companion) sets it up without a PC (installable directly from the GitHub APK, or via Downloader code **`5452369`**), or a [one-time ADB step from a computer](docs/SCREENSAVER.md) on Google TV and Fire OS 7. Anywhere, *Start screensaver* runs it until you press a button. |

## Compatible launchers

Sofadrop implements the standard [Projectivy wallpaper provider plugin API](https://github.com/spocky/projectivy-plugin-wallpaper-provider) and detects compatible launchers automatically.

| Launcher | Wallpapers | Channels | Known limitations |
|---|---|---|---|
| **[Projectivy Launcher](https://github.com/spocky/miproja1)** | Native plugin (static, scrolling synopsis videos, ▶ open-title button, *Focused card*) | Yes | Requires **Projectivy Premium** for wallpaper plugins. Displays up to 100 random wallpapers per refresh and caches the set for 10 minutes. *Focused card* requires enabling channels in Projectivy. |
| **[Monet Launcher](https://github.com/Klevico/Monet-Launcher)** (`v1.1.8+`) | Native plugin — **free** (static, scrolling synopsis videos, ▶ open-title button, *Focused card*) | Yes | *Focused card* requires Monet `v1.1.10+` and enabled channels. |
| **ATV Launcher** | Native plugin | — | No ▶ open-title button and no *Focused card* support. |
| **Folder-based launchers** | Static images via [*Save in a folder*](docs/SETTINGS.md#folder) | Depends on launcher | Static images only: no ▶ open-title button, no *Focused card*, and scrolling synopses are shown as up to 4 static lines. |
| **Stock Android TV / Google TV** | Not supported | Android TV only | Stock home screens don't allow custom wallpaper plugins. Sofadrop's **Screensaver** works on all of them. |

> **Using another launcher — or building one?** If you've tested Sofadrop with another launcher, or you're a launcher developer supporting the wallpaper provider plugin API and want your launcher listed here, please [open a launcher report](https://github.com/rfmarcos/sofadrop/issues/new?template=compatible-launcher.yml) with the launcher name, version, what works and any limitations you've noticed.

## Features

* **Lists & accounts**: TMDB (no account needed), Trakt, Simkl, MDBList, WeTrakr, Stremio/Nuvio catalog add-ons, and your Plex or Jellyfin libraries, collections and playlists — with QR sign-in, cross-service search, watch history and per-list filters, including minimum TMDB votes.
* **Customizable wallpapers**: title logo, ratings (IMDb, Rotten Tomatoes, Metacritic, Letterboxd, MyAnimeList…), metadata, taglines and synopses, director/creator credit, cast and typography in fixed, rotating or custom positions with *Smart framing*, redesigned streaming platform logos in the footer, and *Focused card* in launchers that report card focus.
* **Home screen channels**: publish your lists or current wallpaper set as 2:3 poster or 16:9 Android TV rows with exact *Focused card* matching, customizable cards, and episode cards with next-episode tracking, episode ratings and direct episode links.
* **Where to watch**: streaming availability in your country, opening titles (via ▶, **OK** in the screensaver, or channel cards) across 28 streaming apps, trailers, Nuvio, Stremio, WuPlay, ARVIO, STRMR, AIOStreams, Plex, Jellyfin, Moonfin or Plezy.
* **Standalone screensaver**: full-screen slideshow with digital or analog clock, weather, slide progress, text rotation and customizable remote controls — works with any launcher.
* **Supporter extras** *(optional one-time purchase on Google Play or via Polar in the GitHub APK; everything else is free, with no ads)*: Liquid Glass & adaptive-accent wallpapers with visual variety (up to 4 backdrops per title); rich channel cards (ratings, genres, platforms, layout) & external posters (RPDB, Top Posters, add-ons); and screensaver extras (adaptive/custom clock colours, extra clock styles, animated weather forecast and Rest mode).

Available in **22 languages**, with built-in self-updates on the GitHub APK. Every option is documented in the [settings guide](docs/SETTINGS.md).

## Screenshots

| | |
|---|---|
| ![Sofadrop 2:3 external poster channel in Monet Launcher with Liquid Glass, Smart framing and Focused card](docs/images/monet_posters_en.jpg) | ![Sofadrop 16:9 next-episode channel in Monet Launcher with Liquid Glass and Focused card](docs/images/monet_episodes_en.jpg) |
| ![Sofadrop's lists settings, with the live preview](docs/images/settings_en.jpg) | ![Liquid Glass screensaver style on Blade Runner 2049](docs/images/liquid_glass_en.jpg) |
| ![The Sofadrop screensaver on Stranger Things, with adaptive clock color and progress bar](docs/images/screensaver_en.jpg) | ![Rest mode (Supporter): only the logo and the clock on a black screen](docs/images/rest_mode_en.jpg) |

## Installation

1. <a id="google-play-test"></a>Install it from **[Google Play](https://play.google.com/store/apps/details?id=com.rfmarcos.sofadrop)** on your TV (search for *Sofadrop*). Or, **with [Downloader](https://www.aftvnews.com/downloader/)**, enter the code **`7882519`**, or download the latest APK: [**sofadrop.apk**](https://github.com/rfmarcos/sofadrop/releases/latest/download/sofadrop.apk).
2. For wallpapers, open a compatible launcher's wallpaper plugin settings and pick **🔌 Sofadrop** (e.g. **Settings → Appearance → Wallpaper → Launcher wallpaper** in Projectivy, or the wallpaper provider setting in Monet Launcher — Sofadrop connects automatically on first request), or enable *Wallpapers → Save in a folder* for folder-based launchers.
3. Choose **Configure** there (or open Sofadrop from your apps): a short **guided setup** walks you through what to use, your lists, look and channel cards, with a live preview.

Both versions are the same app. The Google Play version updates through Google Play and uses Google Play billing for Supporter extras; the GitHub APK updates itself and supports Supporter extras via a one-time Polar license key (up to 5 devices; purchases aren't transferable between Google Play and the GitHub APK). Installing the Google Play version over the APK keeps your settings.

> **Google Play Protect** may block the APK's install. Choose **More details → Install anyway**.

<a id="screensaver"></a>
## Screensaver

Choose *Settings → Screensaver → Use as the TV's screensaver*: Sofadrop recognises your TV and opens the right settings or steps. On Google TV and Fire TV, **[Sofadrop Companion](https://github.com/rfmarcos/sofadrop-companion)** switches the screensaver on without a PC (installable directly from the GitHub APK, or via Downloader code **`5452369`**), even on Fire OS 8.1 and above, and lets you map your remote's buttons; you can also do the one-time ADB step from a computer. Sofadrop's own screensaver remote controls work out of the box (OK opens the title, ◀ ▶ change wallpaper, Play/Pause pauses, and keys can be remapped in *Screensaver → Remote controls*). See **[how to switch it on on each device](docs/SCREENSAVER.md)**.

## Support

Sofadrop is free. If you enjoy it, you can become a Supporter (on Google Play or via Polar in the GitHub APK) or [buy me a coffee on Ko-fi](https://ko-fi.com/rfmarcos). Bug reports and ideas are welcome in the [issues](../../issues).

## Credits

* Based on the official [Projectivy wallpaper provider template](https://github.com/spocky/projectivy-plugin-wallpaper-provider) by spocky (Apache 2.0).
* Movie and TV data, images and logos from [TMDB](https://www.themoviedb.org/). *This product uses the TMDB API but is not endorsed or certified by TMDB.*
* Lists and watch history from [Trakt](https://trakt.tv/), [Simkl](https://simkl.com/), [MDBList](https://mdblist.com/) and [WeTrakr](https://wetrakr.com/), Stremio/Nuvio catalog add-ons, and from your own [Plex](https://www.plex.tv/) or [Jellyfin](https://jellyfin.org/) server. *Sofadrop uses Trakt but is not endorsed or certified by Trakt.*
* The Trakt logo is the official dark-background logo from [trakt.tv/branding](https://trakt.tv/branding), used unaltered; the Simkl and MDBList logos come from their own sites; the Jellyfin logo is from [jellyfin-ux](https://github.com/jellyfin/jellyfin-ux) by the Jellyfin contributors ([CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)); the Plex logo is the version on [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Plex_logo_2022_full-color-on-black.svg) (public domain), a trademark of Plex, Inc. Ratings come from MDBList and Trakt; without MDBList, IMDb ratings come from IMDb's official [dataset](https://developer.imdb.com/non-commercial-datasets/) (about 9 MB, refreshed weekly). *Information courtesy of IMDb (https://www.imdb.com). Used with permission.* The IMDb, Rotten Tomatoes, Metacritic, Letterboxd and MyAnimeList logos are the versions on [Wikimedia Commons](https://commons.wikimedia.org/), used unaltered next to each score. All names and logos belong to their owners.
* The Sofadrop screensaver started from [schumi2004](https://github.com/schumi2004)'s work, who also contributed the Dutch translation, the minimum rating, the block list and more. Weather by [Open-Meteo](https://open-meteo.com/). Thanks also to Sofadrop Screensaver by ilee ([itslee.nl](https://itslee.nl)), the first screensaver for Sofadrop's wallpapers, where the Projectivy screensaver tip comes from.
* [Roboto](https://github.com/googlefonts/roboto) (Apache 2.0) and [Nunito](https://github.com/googlefonts/nunito) (SIL Open Font License 1.1) fonts, and Material Icons (Apache 2.0).
* Thanks to [adelatour11/androidtvbackground](https://github.com/adelatour11/androidtvbackground), the script that started [androidtvbackground-reddit](https://github.com/rfmarcos/androidtvbackground-reddit) and, through it, this app.

## License

Sofadrop is free to use, but from 1.3.0 on it isn't open source. Version 1.2.4 and earlier were published under the Apache License 2.0 ([LICENSE](LICENSE)), and their code stays available under it.
