# The Sofadrop screensaver

Back to the [README](../README.md).

Sofadrop includes a built-in screensaver that shows your wallpapers full screen with a clock (and the weather, if you want). It works with or without Projectivy. Set it up in *Settings → Screensaver*; *Start screensaver*, there, shows it right away.

While it runs, the built-in **remote controls** are on by default: **OK** opens the title on screen (*Opening a title*), **◀ ▶** go to the previous and next wallpaper, **⏯ Play/Pause** pauses the slideshow, **▲ ▼** and any other button exit, and the **volume and mute keys** keep it open instead of closing it. A brief on-screen help shows the active keys when needed. Every button can be remapped in *Settings → Screensaver → Remote controls*: **OK (center)**, **Left**, **Right**, **Up**, **Down**, **Play/Pause** and **Other buttons** can open the title, watch the trailer, go to the next or previous wallpaper, pause or resume, block the title, toggle Rest mode, exit or do nothing (*Do nothing* on other buttons means only Back exits). *Keep open on volume keys*, *Show controls hint* and *Reset controls* are there too. **Back** always closes the screensaver (in timed Rest mode, the first press only wakes the wallpapers). Turn *Remote controls* off and any button exits the screensaver immediately, like a regular TV screensaver.

![The Sofadrop screensaver with its clock](images/screensaver_en.jpg)

## Which steps are mine?

You don't need to know your device: in Sofadrop, open *Settings → Screensaver → Use as the TV's screensaver*. Sofadrop recognises the TV and opens the right settings or the right steps. This table is the same thing in short:

| Your device | How | Computer needed? |
|---|---|---|
| **Android TV** (NVIDIA Shield, Xiaomi Mi Box, Philips and many other TVs) | [Choose Sofadrop in the TV's settings](#android-tv) | No |
| **Google TV** (Chromecast with Google TV, Google TV Streamer, TVs with Google TV) | **[Sofadrop Companion](#sofadrop-companion)** (recommended, no PC) or [switch it on once from a computer](#google-tv) | No |
| **Fire TV with Fire OS 7** | **[Sofadrop Companion](#sofadrop-companion)** (recommended, no PC) or [from a computer](#fire-os-7) (not tested) | No |
| **Fire TV with Fire OS 8.1 or above** | **[Sofadrop Companion](#sofadrop-companion)** (recommended, no PC) or [start it by hand](#fire-os-8) | No |

On a Fire TV, the version is in *Settings → My Fire TV → About*.

Sofadrop runs on Android 7.1 or later (API 25; Fire OS 6 and above).

On any device, *Start screensaver* shows it until you press a button, and *Start when Sofadrop is left open* starts it after 5 minutes (or the time you choose) when Sofadrop's settings are left on screen. Launchers can start it too.

<a id="sofadrop-companion"></a>
## Recommended: Sofadrop Companion (no computer)

**[Sofadrop Companion](https://github.com/rfmarcos/sofadrop-companion/releases/latest)** sets Sofadrop up as your screensaver without a computer:

* **Google TV**: pair it from your phone's browser with a QR code.
* **Fire OS 7**: it turns on ADB on the TV by itself.
* **Fire OS 8.1 and above**: it detects Ambient Experience and opens Sofadrop's screensaver.
* It also lets you assign your remote's buttons.

Install it on the TV with **[Downloader](https://www.aftvnews.com/downloader/)**: enter the code **`5452369`**. In the GitHub version of Sofadrop you can also download and install it from *Settings → Screensaver → Use as the TV's screensaver*.

If you prefer to do it yourself, follow the steps for your device below.

<a id="android-tv"></a>
## Android TV

1. In Sofadrop: *Settings → Screensaver → Use as the TV's screensaver*.
2. Android's screensaver settings open: choose **Sofadrop**.
   On TVs without a direct link, Android's settings open instead: go to *Device Preferences → Screen saver* and choose **Sofadrop** (the names can change with the TV's brand).

<a id="google-tv"></a>
## Google TV

Google TV only lists Google's own screensavers, so Sofadrop has to be switched on **once**. The easiest way is **[Sofadrop Companion](#sofadrop-companion)**: install it, pair it from your phone's browser with the QR code it shows, and it does the rest. No computer needed.

If you prefer a computer on the same Wi-Fi as the TV, it takes about 10 minutes. Sofadrop shows these same steps on the TV, with its address filled in (*Use as the TV's screensaver*), and a QR code that opens this page on your phone.

**On the computer, first:** download Google's [platform-tools](https://developer.android.com/tools/releases/platform-tools) (Windows, Mac or Linux), unzip it and open a terminal in the `platform-tools` folder. On Windows: open the folder, type `cmd` in the address bar and press Enter.

**On the TV:**

1. **Turn on the developer options**: *Settings → System → About*, then press **OK** 7 times on *Android TV OS build*. A message says you're now a developer.
2. **Turn on wireless debugging**: *Settings → System → Developer options → Wireless debugging*. Switch it on, then choose *Pair device with pairing code*. A window shows an address with a port, and a 6-digit code: leave it open.

**On the computer**, type these commands, one at a time. Replace `IP`, `PORT` and `CODE` with what the TV shows (on Mac and Linux, write `./adb` instead of `adb`):

3. **Pair**, with the address, port and code from the pairing window:
   ```
   adb pair IP:PORT CODE
   ```
   It answers `Successfully paired`. The pairing window on the TV closes.
4. **Connect**, with the port shown on the *Wireless debugging* screen, under *IP address & port*. **It's a different port from the pairing one**:
   ```
   adb connect IP:PORT
   ```
   It answers `connected to …`.
5. **Make Sofadrop the screensaver**:
   ```
   adb shell settings put secure screensaver_components com.rfmarcos.sofadrop/com.rfmarcos.sofadrop.SofascreenService
   ```
   It answers nothing: that means it worked.

That's all. Back in Sofadrop, *Is it on now?* turns green. Wireless debugging and the developer options can be turned off again.

If Google's screensaver ever comes back (after a system update, for example), repeat the steps.

**No computer?** Besides Sofadrop Companion, a phone on the same Wi-Fi works too, with a terminal app that has `adb` (not tested yet):

* **Android**: [Termux](https://play.google.com/store/apps/details?id=com.termux), then `pkg update` and `pkg install android-tools`.
* **iPhone**: [iSH Shell](https://ish.app/), then `apk update` and `apk add android-tools`.

Then type the same commands.

<a id="fire-os-7"></a>
## Fire TV with Fire OS 7

The easiest way is **[Sofadrop Companion](#sofadrop-companion)**: it sets Sofadrop up without a computer.

Otherwise, these steps haven't been tested with Sofadrop yet. Sofadrop shows them on the TV too, with its address filled in (*Use as the TV's screensaver*). You need a computer on the same Wi-Fi, with Google's [platform-tools](https://developer.android.com/tools/releases/platform-tools) (see [Google TV](#google-tv) to set them up), or a phone (see *No computer?* there).

1. Turn on the developer options: *Settings → My Fire TV → About*, then press **OK** 7 times on the device's name.
2. Turn on *Settings → My Fire TV → Developer options → ADB debugging*. The TV's address (`IP`) is in *About → Network*.
3. On the computer:
   ```
   adb connect IP:5555
   ```
   The TV asks whether to allow USB debugging: choose **OK**. Then:
   ```
   adb shell settings put secure screensaver_components com.rfmarcos.sofadrop/com.rfmarcos.sofadrop.SofascreenService
   adb shell settings put secure screensaver_default_component com.rfmarcos.sofadrop/com.rfmarcos.sofadrop.SofascreenService
   adb shell settings put secure contextual_screen_off_timeout 300000
   adb shell settings put secure screensaver_enabled 1
   ```
   `300000` starts the screensaver after 5 minutes (in milliseconds).

<a id="fire-os-8"></a>
## Fire TV with Fire OS 8.1 or above

Fire OS 8.1 and above can't use another screensaver, not even with `adb`: Amazon's Ambient Experience always takes over. **[Sofadrop Companion](#sofadrop-companion)** handles it on the TV: it detects Ambient Experience and opens Sofadrop's screensaver. Without it, use *Start screensaver*, or *Start when Sofadrop is left open*.

## It doesn't start

* **Wait long enough**: it starts after the TV has been idle for the time set in the TV's settings, and not while a video plays.
* **With Projectivy**: turn off Projectivy's *Settings → Appearance → Launcher Idle Mode → Prevent system screensaver*, then restart the TV. Otherwise Projectivy keeps any screensaver from starting.
* **Check it's on**: *Settings → Screensaver → Use as the TV's screensaver* says *On* once Sofadrop is the TV's screensaver.

## Going back

To Google's screensaver (connect as in steps 1–4 of [Google TV](#google-tv) first):

```
adb shell settings put secure screensaver_components com.google.android.apps.tv.dreamx/.service.Backdrop
```

To Amazon's, on Fire OS 7:

```
adb shell settings put secure screensaver_components com.amazon.bueller.photos/.daydream.ScreenSaverService
adb shell settings put secure screensaver_default_component com.amazon.bueller.photos/.daydream.ScreenSaverService
```

On Android TV, choose another screensaver in the TV's settings.
