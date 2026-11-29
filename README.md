# custom-pload

A curated, automated payload catalog for
[ps5-payload-manager](https://github.com/itsPLK/ps5-payload-manager)'s
[custom repository format](https://github.com/itsPLK/ps5-payload-manager/blob/main/CUSTOM_REPOSITORIES.md).
A GitHub Action rebuilds the catalog every 3 hours from the upstream release
APIs — newest version, SHA-256 checksum, publish date, description, icons.
No binaries are hosted here: every entry links to an upstream release and
belongs to its author. Install third-party content at your own risk.

[![Update payloads.json](https://github.com/Klefki-cmd/custom-pload/actions/workflows/update-payloads.yml/badge.svg)](https://github.com/Klefki-cmd/custom-pload/actions/workflows/update-payloads.yml)

## Quick start

Open the Payload Manager dashboard from a phone or PC browser. Sources are
managed there, not on the console.

1. Go to **Settings → Manage Sources → Add Source**.
2. Paste `https://Klefki-cmd.github.io/custom-pload/payloads.json` — the GitHub
   Pages address. This repo is private, so a raw `githubusercontent` link
   returns 404 for the manager; Pages is the way to serve it.
3. Enable Pages once in repo **Settings → Pages**: source "Deploy from a
   branch", branch `main`, root `/`. The catalog files live at the repo root,
   so Pages serves them as-is.
4. If the list stays empty, enable third-party payload repositories in Settings.

Payload Manager matches an installed payload to a catalog entry by its stable
`id` **plus this source URL** (filename is not a match key). The **Update**
button appears when the catalog version is newer, or when the version is equal
and the checksum differs. Use this exact URL and do not edit it after adding
the source — changing the URL breaks update detection for everything installed
from it. Payloads whose project publishes no `.elf` payload are skipped on
purpose, and every skipped upstream is recorded in `payloads.json` with the
reason. The description, author, icon and README shown in the dashboard all
come from this catalog (`details_url` points at each project's README).

## Payloads

The full catalogue as of the last scheduled build:

<!-- STATS_START -->
**25 records** — Categories: Compression 3, Files & Saves 1, Games 2, Installer 1, Jailbreak 1, Loaders 2, Manager 1, Mounting 1, Networking & Servers 3, Patching 2, Store 1, System & Jailbreak 4, Utilities & Tools 3.
<!-- STATS_END -->
<!-- PAYLOADS_START -->
| Payload | Version | Category | Description | Updated | Download |
| --- | --- | --- | --- | --- | --- |
| [Game Compressor](https://github.com/juma-sayeh/PS5-Game-Compressor) | `v1.0.4` | Compression | Standalone PS5 payload for compressing, unpacking, validating, and repairing ShadowMountPlus-mounted games. | `2026-08-21` | [Download](https://github.com/juma-sayeh/PS5-Game-Compressor/releases/download/v1.0.4/game-compressor.elf) |
| [LegacyJB](https://github.com/Phoenixx1202/LegacyJB) | `1.2.1` | Jailbreak | PS5 payload that provides a jailbreak service for supported applications. | `2026-09-29` | [Download](https://github.com/Phoenixx1202/LegacyJB/releases/download/1.2.1/LegacyJB.elf) |
| [Prospero Manager](https://github.com/notmaj0r/ProsperoMgr) | `v1.2.1` | Manager | All-In-One manager for your PS5. | `2026-11-15` | [Download](https://github.com/notmaj0r/ProsperoMgr/releases/download/v1.2.1/ProsperoMgr.elf) |
| [exFAT2AMPR](https://github.com/exFAT2AMPR/exfat2ampr) | `v1.104` | Compression | Convert PS5 game dumps to AMPR LZ4. | `2026-10-14` | [Download](https://github.com/exFAT2AMPR/exfat2ampr/releases/download/v1.104/exfat2ampr.elf) |
| [PS5 Game Updater](https://theghostonline.dev/theghostonline/PS5-Game-Updater) | `v1.1.2` | Installer | Update your installed PS5 games on the console. Finds the newest official update for each game and installs it, applying a backport when the update needs a newer firmware. No PC needed. | `2026-10-28` | [Download](https://theghostonline.dev/theghostonline/PS5-Game-Updater/releases/download/v1.1.2/game-updater.elf) |
| [LZ4 Compression for PS5](https://theghostonline.dev/theghostonline/PS5-LZ4-Compression) | `v1.6.4` | Compression | Shrink PS5 games on the console into LZ4 asset packs that APR-EMU reads while the game runs. Every file is checked before anything is deleted. | `2026-10-26` | [Download](https://theghostonline.dev/theghostonline/PS5-LZ4-Compression/releases/download/v1.6.4/lz4-compression.elf) |
| [PS Patch System](https://github.com/illusionyy/ps-patch-system) | `20261011.033358` | Patching | App patching system for PS4/PS5 games: FPS, resolution and UI patches. Load this first; other patch payloads (e.g. VI-Patch) need it running. | `2026-10-11` | [Download](https://github.com/illusionyy/ps-patch-system/releases/download/38108724867/patch-bundle-loader-prospero.elf) |
| [VI-Patch](https://github.com/ZiZc3/VI-Patch) | `v1.6` | Patching | Patch payload for Grand Theft Auto VI on PS5: 60 FPS, weather fixes, third-person FOV, 720p, ultrawide, unlocked hidden settings. Needs PS Patch System running. | `2026-11-29` | [Download](https://github.com/ZiZc3/VI-Patch/releases/download/v1.6/vi-patch.elf) |
| [Kraken Mount](https://github.com/quer3q/kraken-mount) | `v0.4.2` | Mounting | Minimalist PS5 game mounter supporting PKG, folder dumps, zstd, lz4, exFAT and .ffpfsc images. ShadowMountPlus-compatible API. | `2026-11-27` | [Download](https://github.com/quer3q/kraken-mount/releases/download/v0.4.2/kraken-mount.elf) |
| [Orbit Store](https://github.com/saawant12/orbit-store-ps5) | `v1.9.7` | Store | Homebrew game store for jailbroken PS5: browse, download and install a 3,000+ game catalogue on the console. Free up space, custom link downloads. Runs as an ELF with a browser UI. | `2026-11-23` | [Download](https://github.com/saawant12/orbit-store-ps5/releases/download/v1.9.7/orbit_store.elf) |
| [PS5 Dump Forge](https://github.com/quer3q/ps5-dump-forge) | `v0.6.0` | Utilities & Tools | Converts and edits PS5 game dumps (folders, exfat, ffpkg, ffpfs, ffpfsc, FPKG, archives) and packs them into zstd or LZ4 asset packs. The web UI opens on port 8095. | `2026-11-26` | [Download](https://github.com/quer3q/ps5-dump-forge/releases/download/v0.6.0/ps5-dump-forge-0.6.0-ps5.elf) |
| [nanoDNS](https://github.com/drakmor/nanoDNS) | `0.4` | Networking & Servers | Local DNS proxy server | `2026-08-04` | [Download](https://github.com/drakmor/nanoDNS/releases/download/0.4/nanodns.elf) |
| [kstuff-lite](https://github.com/EchoStretch/kstuff-lite) | `v1.11` | System & Jailbreak | Lite version of kstuff | `2026-09-20` | [Download](https://github.com/EchoStretch/kstuff-lite/releases/download/v1.11/kstuff.elf) |
| [ShadowMountPlus](https://github.com/drakmor/ShadowMountPlus) | `1.7beta12` | Games | A fully automated, background 'Auto-Mounter' payload for Jailbroken PlayStation 5 consoles. | `2026-11-08` | [Download](https://github.com/drakmor/ShadowMountPlus/releases/download/1.7beta12/shadowmountplus.elf) |
| [WebKit-Autoloader-Installer](https://github.com/itsPLK/ps5-webkit-autoloader) | `v0.8.4` | Loaders | Installs WebKit Autoloader on homescreen (FW 7.00-13.60) | `2026-11-23` | [Download](https://github.com/itsPLK/ps5-webkit-autoloader/releases/download/v0.8.4/webkit-autoloader-installer_v0.8.4.elf) |
| [etaHEN](https://github.com/etaHEN/etaHEN) | `2.5B` | System & Jailbreak | AIO HEN payload | `2025-12-25` | [Download](https://github.com/etaHEN/etaHEN/releases/download/2.5B/etaHEN-2.5B.bin) |
| [onionHEN](https://github.com/aydencharles/onionHEN) | `v0.9.0` | System & Jailbreak | A homebrew enabler and Toolbox for jailbroken PS5 consoles, built on etaHEN | `2026-10-15` | [Download](https://github.com/aydencharles/onionHEN/releases/download/v0.9.0/OnionHEN.elf) |
| [PKG-Manager](https://github.com/itsPLK/ps5-pkg-manager) | `v1.5.1` | Games | Browse and install PKGs from USB, disc, or SMB shares directly on your PS5 | `2026-10-10` | [Download](https://github.com/itsPLK/ps5-pkg-manager/releases/download/v1.5.1/pkg-manager_v1.5.1.elf) |
| [ps5-web-file-manager](https://github.com/owendswang/ps5-web-file-manager) | `v1.15` | Files & Saves | A file manager for PS5 with a web UI | `2026-11-26` | [Download](https://github.com/owendswang/ps5-web-file-manager/releases/download/v1.15/web-file-mgr-v1.15.elf) |
| [elfldr](https://github.com/ps5-payload-dev/elfldr) | `v0.28` | Loaders | An ELF loader for jailbroken PS5s that accepts payloads on port 9021 | `2026-11-19` | [Download](https://github.com/ps5-payload-dev/elfldr/releases/download/v0.28/elfldr-ps5.elf) |
| [ps5Upload](https://github.com/phantomptr/ps5upload) | `v13.0.6` | Networking & Servers | Send games, apps and homebrew to a jailbroken PS5, and manage the console from your computer, phone, or browser. Requires the PC companion app. | `2026-11-29` | [Download](https://github.com/phantomptr/ps5upload/releases/download/v13.0.6/ps5upload-13.0.6.elf) |
| [ftpsrv (drakmor fork)](https://github.com/drakmor/ftpsrv) | `1.16-ng-stable` | Networking & Servers | drakmor's maintained fork of the ftpsrv FTP server, accepting connections on port 2121. | `2026-09-20` | [Download](https://github.com/drakmor/ftpsrv/releases/download/1.16-ng-stable/ftpsrv-ps5.elf) |
| [KeepAwake](https://github.com/mortyzip/keepawake) | `v1.5.0` | Utilities & Tools | Keeps the PS5 awake while a game is running - prevents the console from auto-suspending. | `2026-10-09` | [Download](https://github.com/mortyzip/KeepAwake/releases/download/v1.5.0/keepawake_ps5_v1.5.0.elf) |
| [apr-emu-updater](https://github.com/tsuramatsu1/apr-emu-updater) | `v2.0.6` | Utilities & Tools | PS5 payload that keeps APR Emu up to date on installed titles, from a web interface on the console. | `2026-08-29` | [Download](https://github.com/tsuramatsu1/apr-emu-updater/releases/download/v2.0.6/apr_emu_updater_v2.0.6.elf) |
| [kstuff](https://github.com/EchoStretch/kstuff) | `v1.6.7` | System & Jailbreak | All-in-one homebrew manager payload: install, update, delete FPKG and manage games from a browser UI on the console. | `2026-01-04` | [Download](https://github.com/EchoStretch/kstuff/releases/download/v1.6.7/kstuff.elf) |
<!-- PAYLOADS_END -->

`Payload` links to the upstream repository; `Updated` is that release's publish
date; `Download` is the direct binary URL. Checksums are taken from the
upstream release (GitHub asset digest / SHA256SUMS), never computed here.

## Skipped upstreams

Repositories that do not ship an installable `.elf`/`.bin` are recorded under
`skipped` in `payloads.json` with the reason. Current entries:

| Repository | Why skipped |
| --- | --- |
| [pegasus-ps5/pegasus-dl](https://github.com/pegasus-ps5/pegasus-dl) | No ELF payload: releases from native-v2.0.3 ship native-release.json/.sig + PPSA99998.ffpfsc. Pegasus DL installs as a native app through its own updater. |

## Maintaining

`payloads.json`, the stats block and the table above are generated; the
sections around them are hand-written and survive every run.

| What | Where |
| --- | --- |
| Add a payload | one line in `CATALOG` in `.github/workflows/update-payloads.yml` (provider, repo, stable id, display name, asset regex, category, description). Author, icon key, version, checksum, links are derived automatically. |
| Remove / skip an upstream | move it to `SKIPPED` with a reason, recorded under `skipped` in `payloads.json`. |
| Icons | `icons.json` in this repo; each payload's `icon_key` is its stable id. Square SVG/PNG/JPEG data URIs ≤ 12,288 characters. |
| README table + stats | auto-rendered between the `<!-- STATS_* -->` / `<!-- PAYLOADS_* -->` marker comments. Do not edit inside the markers — the next scheduled build overwrites them. |

The console matches an installed payload to a catalog entry by stable `id` plus
the source URL — not by filename. Renaming an id re-slots the payload (losing
its slot, favorites and autoload entries); renaming an asset does not break
the Update button, it only changes the shown filename. Prefix ids with
`klfki-` when an id would collide with the official repository (e.g.
`ps-patch-system`), and never edit the published source URL after users add
it. The workflow normalizes pure-digit release-ID tags (like `38108724867`)
to a monotonic `YYYYMMDD.HHMMSS` version, because an 11-digit number
permanently beats any future `v1.7.0`-style tag. A run that produces no
payloads refuses to overwrite `payloads.json`.

## Support & suggestions

Missing a payload, or something wrong with an entry? Report it in the
[Issues section](https://github.com/Klefki-cmd/custom-pload/issues/new).
