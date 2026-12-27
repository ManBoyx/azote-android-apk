<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/logo-clair.svg">
  <img src="media/logo-sombre.svg" alt="Azote" width="380">
</picture>

### Azote, in your pocket.

[Français](README.md) · **English**

[**Download**](#download) · [**Install**](#install) · [**Azote on PC**](https://github.com/ManBoyx/azote/blob/HEAD/README.en.md)

</div>

![Three phones running Azote: a page in dark mode, the home screen and the column layout](media/couverture.webp)

A 3 MB Android browser with an ad blocker, a dark mode for every site and three layouts to choose from. It is written in Kotlin, with no interface library.

> [!NOTE]
> This is an **alpha**. It works, but it is very young: keep another browser at hand. The app itself is in French only for now.

## Pick your layout

Azote asks the first time you open it. You can change your mind in the settings and see the result right away.

| Bottom | Column | Pill |
|:---:|:---:|:---:|
| ![The bottom layout](media/accueil.webp) | ![The column layout](media/colonne.webp) | ![The pill layout](media/pastille.webp) |
| Everything under your thumb | Just like on the PC | The whole page |

## What it does

| Read | Sort | Adjust |
|:---:|:---:|:---:|
| ![A Wikipedia page in dark mode](media/page.webp) | ![The open tabs](media/onglets.webp) | ![The page menu](media/menu.webp) |

- **Ads disappear**, thanks to uBlock Origin's filter lists.
- **Bright sites turn dark.** You can switch dark mode off site by site.
- **Tabs go to sleep.** Only the last ones you looked at stay in memory, one to three depending on your phone. The others come back where you left them.
- **Private tabs** stay out of your history and are not restored after closing the app.
- **Import** brings in bookmarks and history from several browsers at once, using their export files.
- **Links from other apps** open in Azote, and Back returns you to where you came from.
- **Your data stays on the phone.** Camera, microphone and location are only requested when a site needs them.

## Download

| | Azote léger | Azote |
|---|---|---|
| **File** | [**Azote-leger.apk**](https://github.com/ManBoyx/azote-android-apk/releases/latest/download/Azote-leger.apk) | [**Azote-arm64.apk**](https://github.com/ManBoyx/azote-android-apk/releases/latest/download/Azote-arm64.apk) |
| **Who it is for** | Almost everyone | Those who want the real uBlock Origin |
| **Engine** | Android's own (WebView) | Firefox's (GeckoView) |
| **Size** | 3 MB | 104 MB |
| **Blocker** | Ours, with uBlock Origin Lite's lists | uBlock Origin, unmodified |
| **Dark mode** | The engine's own | Persienne, as on the PC |
| **Phone** | Android 10 or later | Android 10 or later, 64-bit (arm64) |

If in doubt, take **Azote léger**. Both can be installed side by side.

## Install

1. Download the APK from your phone, then open it.
2. Android asks you to allow installs from your browser: accept.
3. On first launch, pick your layout and make Azote your default browser if you like.

**To update,** install the new version over the old one: your tabs, bookmarks and settings stay.

<details>
<summary><b>Check a file</b></summary>

<br>

The checksums are in [SHA256SUMS.txt](https://github.com/ManBoyx/azote-android-apk/releases/latest/download/SHA256SUMS.txt). On a computer, in the folder with the APKs:

```sh
sha256sum --ignore-missing -c SHA256SUMS.txt
```

</details>

## Still missing

- In Azote léger, clearing private tabs' cookies when they are closed
- Password import
- Automatic updates
- An English interface

## This repository

It holds the versions to download, not Azote's code.

## Thanks to

- [uBlock Origin](https://github.com/gorhill/uBlock) and [uBlock Origin Lite](https://github.com/uBlockOrigin/uBOL-home), by Raymond Hill and contributors, under GPL-3.0
- [GeckoView](https://github.com/mozilla-firefox/firefox), by Mozilla, under MPL-2.0
- [Inter](https://github.com/rsms/inter), by Rasmus Andersson, under OFL 1.1

In the screenshots, the "Azote" and "Néon" pages come from Wikipedia, under CC BY-SA 4.0.
