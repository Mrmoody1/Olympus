# Under the hood

For the curious: how Mythstead is put together, what it's written in and why. This page explains the design without the code itself.

## The big picture

Mythstead is a set of small, separate apps that run on one PC and are tied together by a home screen. Each app does one job and runs as its own background service, so if one stops, the others keep going. Olympus watches all of them.

```
          Your phone / laptop / TV
                    │   (private, encrypted network: no open ports)
                    ▼
 ┌──────────────── Your PC at home ────────────────┐
 │  Olympus  ── home screen, health, alerts         │
 │     │                                            │
 │     ├─ Apollo · Phantasos · Clio   (media)       │
 │     ├─ Chrysos · Athena · Hermes   (money, docs) │
 │     ├─ Cerberus · Mnemosyne · Hestia · Aegis     │
 │     ├─ Echo                        (voice)       │
 │     └─ Kronos                      (backups)     │
 │                                                  │
 │  Argus · Performance · Iris · Talos (built in)   │
 └──────────────────────────────────────────────────┘
```

Nothing is exposed to the internet. Your devices reach the PC over a private, encrypted network between your own devices, so there's no port forwarding, no public address and no certificates to manage.

## Languages and tools

| Part | Written in |
|---|---|
| The app servers (Olympus, Apollo, Phantasos, Chrysos, Athena, Clio, Hermes, Echo) | **Python 3**, using only its standard library where possible |
| The apps you see | Plain **HTML, CSS and JavaScript**, with no front-end framework and no build step |
| Installer, updater, backups and the `mythstead` command | **Bash** |
| Health checks, self-test, security check, problem report | **Python** |
| Windows support | **PowerShell**, with Mythstead running inside its own private Linux system on the PC |

**Why so plain?** Fewer moving parts means fewer things that break on someone else's PC. There's no package manager to run, nothing to compile, and no framework updates to chase. Mythstead's own apps start in a moment and use little memory.

## How it's organised

```
mythstead/
├── install.sh        one-step installer
├── update.sh         swaps in a new version, keeps your data, can roll back
├── versions.conf     the exact, tested version of every outside program
├── apps/             one folder per app: its server, its web pages, its setup
├── backup/           Kronos
├── tools/            the mythstead command, self-test, health and security checks
└── docs/             guides and troubleshooting
```

Every app folder follows the same shape:

- **setup**: installs the app, creates its service and links it to Olympus
- **server**: a small web server holding the app's own logic
- **web**: the pages you use on your phone or PC

So adding an app later is the same as adding it during setup. The installer runs that app's setup, and Olympus finds it.

## Design rules

- **Each app stands alone.** Apps talk to each other over simple web requests, never by reaching into each other's files. One app failing never takes another down.
- **Your data lives in one place.** Media, app data and settings each have one clear home, so backups, moves and uninstalls know exactly what to touch, and never touch your media.
- **Tested versions.** Setup installs the exact build of each outside program that was tested. The container apps stay pinned to those versions until a Mythstead update moves them on. Jellyfin, Navidrome, Tailscale and AdGuard Home update to their own newest release when you press **Update all**. Nothing changes until you press it.
- **Run it again safely.** The installer can run as many times as you like. It picks up where it left off, and keeps your settings and data.
- **Updates can be undone.** Each update keeps the previous version, and one command puts it back.
- **Offline first.** Music naming, voice recognition, voice replies and document reading all run on your own PC. Anything online is opt-in.
- **Installable on your phone.** Every app installs to your phone's home screen like a normal app, and works offline for downloaded music and films.
- **It checks itself.** A self-test signs in to each app and uses it the way a person would, then reports in plain English. It runs by itself after setup, and any time you ask.

## Some of the more interesting parts

- **Music tidying (Lyra, inside Apollo):** works out what a song is from its tags, its file name and the songs around it, without sending anything online. When it isn't sure, it asks you with its best guess already filled in.
- **Film and show filing:** turns names like `breaking.bad.s02e05.720p.mkv` into a tidy library, keeps subtitles with their film, and never deletes or overwrites anything.
- **Voice control (Echo):** speech recognition and a natural voice both run on the PC, with no cloud speech service.
- **Document reading (Athena):** reads scanned letters and bills on the PC so you can search them by any word, and files them for you.
- **Backups (Kronos):** encrypted, deduplicated nightly snapshots to any mix of USB drives, hard drives and clouds, with a restore button in Olympus and a paper emergency kit for the worst case.
- **The security check (Talos):** every six hours it looks at what's listening on the network and how the PC is set up, explains anything unusual, and never changes anything by itself.

## Standing on good shoulders

Where a proven open-source project already does a job well, Mythstead installs it from its official source on your PC and wires it in, instead of reinventing it. These projects aren't part of Mythstead and aren't sold with it; each stays under its own licence.

| What you see | What does the heavy lifting underneath |
|---|---|
| Apollo (music) | [Navidrome](https://www.navidrome.org) |
| Phantasos (films and shows) | [Jellyfin](https://jellyfin.org) |
| Cerberus (passwords) | [Vaultwarden](https://github.com/dani-garcia/vaultwarden), which works with the free Bitwarden apps |
| Mnemosyne (photos) | [Immich](https://immich.app) |
| Clio (audiobooks, e-books, podcasts) | [Audiobookshelf](https://www.audiobookshelf.org) |
| Hermes (your own Drive) | [Nextcloud](https://nextcloud.com), for syncing and share links |
| Hestia (smart home) | [Home Assistant](https://www.home-assistant.io) |
| Aegis (ad blocking) | [AdGuard Home](https://adguard.com/adguard-home/overview.html) |
| Kronos (backups) | [restic](https://restic.net) and [rclone](https://rclone.org) |
| Chrysos investments | [Ghostfolio](https://ghostfol.io) |
| Phone alerts | [ntfy](https://ntfy.sh) |
| Reaching your PC from anywhere | [Tailscale](https://tailscale.com) |

The full list, with every licence, comes with the download.

**What Mythstead adds on top** is the part that makes it usable without technical knowledge: the installer, the Olympus home screen, the apps' own pages you use on your phone and PC, music and film filing (Lyra), the budget app, document reading, voice control, the backup manager, the health, network and security checks, the self-test, updates and rollback, and moving to a new PC.

**Where it's heading.** Where an outside part makes things harder than they need to be, Mythstead replaces it with its own. Chrysos replaced a separate budgeting app, Athena replaced a separate document manager, and Lyra names your music on your PC instead of relying on an online service. The aim is fewer moving parts, more of it built for this one job, and every outside program on a version tested with Mythstead.

## Tested on

Linux Mint 22, Ubuntu Server 24.04 (on a mini PC running all day), and Windows 11 (beta). Each one was tested from a fresh install through backup, restore, update, rollback, uninstall, reinstall and moving to a new PC.
