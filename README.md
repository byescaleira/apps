<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/header-dark.svg">
  <img src="docs/readme/header-light.svg" alt="byescaleira apps. An AltStore and SideStore source for Rafael's apps" width="100%">
</picture>

<p align="center">
<img alt="Source" src="https://img.shields.io/badge/source-AltStore%20%7C%20SideStore-62626a?labelColor=232227">
<img alt="Apps" src="https://img.shields.io/badge/apps-1-62626a?labelColor=232227">
<img alt="Python" src="https://img.shields.io/badge/python-3-3776AB?labelColor=232227&logo=python&logoColor=white">
<img alt="License" src="https://img.shields.io/badge/license-MIT-62626a?labelColor=232227">
</p>

<p align="center">
An AltStore and SideStore source for Rafael's apps, a personal project.<br>
Add the source once, and new versions of its apps show up in AltStore or SideStore.
</p>

<p align="center">
<a href="#-status">Status</a> · <a href="#-features">Features</a> · <a href="#-getting-started">Getting started</a> · <a href="#-documentation">Documentation</a> · <a href="#-license">License</a>
</p>

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/mark-dark.svg"><img src="docs/readme/mark-light.svg" alt="" width="24"></picture> Status

The source lists one app. The apps here are sideload builds: they install through AltStore or SideStore, not through the App Store.

| App | Version | What it does | Repository |
| --- | --- | --- | --- |
| IPA | 1.0 (build 1) of 2026-10-16, for iOS 27.0 or later | Searches the App Store in any country and shows app details and identifiers | [byescaleira/ipa](https://github.com/byescaleira/ipa) |

| | |
| --- | --- |
| Source URL | `https://byescaleira.github.io/apps/source.json` |
| Served by | GitHub Pages, from the `main` branch |
| Built with | A JSON source file, two static HTML pages and one Python 3 script |

IPA is an unofficial personal app. It is rebuilt from [DLiPA](https://github.com/AhmedBafkir/DLiPA) by Ahmed Bafkir, on top of [ipatool](https://github.com/majd/ipatool) by Majd Alfhaily.

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/mark-dark.svg"><img src="docs/readme/mark-light.svg" alt="" width="24"></picture> Features

- **One source for both stores.** `source.json` lists each app with its versions, release notes and screenshots, in the format AltStore and SideStore read.
- **An add page.** `index.html` has an "Add to AltStore" and an "Add to SideStore" button, each opening the app with the source URL.
- **A version script.** `scripts/add-version.py` adds a version to an app in `source.json` and makes it the current one. Running it again for the same version and build replaces the old entry.
- **IPA's privacy policy.** `privacy/index.html` holds it in English and Brazilian Portuguese.

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/mark-dark.svg"><img src="docs/readme/mark-light.svg" alt="" width="24"></picture> Getting started

To add the source:

1. On your iPhone or iPad, open `https://byescaleira.github.io/apps` and tap "Add to AltStore" or "Add to SideStore".
2. Or, in AltStore, go to Browse › Sources › `+` and paste `https://byescaleira.github.io/apps/source.json`.

To add a version of an app:

1. In the app's repository, build the unsigned `.ipa` and attach it to a GitHub Release.
2. Here, add the version with the script. It needs only Python 3:

   ```sh
   scripts/add-version.py <bundle id> <version> <build> <ipa url> <size in bytes> \
     --min-os 27.0 --notes "<what is new>"
   ```

3. Commit and push to `main`. GitHub Pages builds the site from that branch.

For IPA, `scripts/release.sh` in the IPA repository creates the release and runs this script for you. You still commit and push here.

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/mark-dark.svg"><img src="docs/readme/mark-light.svg" alt="" width="24"></picture> Documentation

| Document | What it holds |
| --- | --- |
| [Source](source.json) | The apps, versions, release notes and screenshots that AltStore and SideStore read |
| [Add page](index.html) | The page with the "Add to AltStore" and "Add to SideStore" buttons |
| [IPA privacy policy](privacy/index.html) | What IPA keeps on the device and who it talks to |
| [Version script](scripts/add-version.py) | Adds a version to an app in the source |
| [Index](docs/README.md) | Every file in this repository and what it is for |

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/mark-dark.svg"><img src="docs/readme/mark-light.svg" alt="" width="24"></picture> License

Licensed under the [MIT License](LICENSE). The screenshots in `screenshots/ipa/` show other companies' app icons and names, which stay their owners' and are not covered by this license.

AltStore, SideStore, Apple and App Store are trademarks of their owners, used here only to name what the source works with. This project is not affiliated with, endorsed by or sponsored by any of them.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/footer-dark.svg">
  <img src="docs/readme/footer-light.svg" alt="byescaleira" width="100%">
</picture>

<p align="center"><sub>Part of <a href="https://byescaleira.com">byescaleira</a></sub></p>
