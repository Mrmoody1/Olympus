# Why Mythstead exists

## The idea

Most of us pay every month to rent things we could own. Music goes in one app, films in another, photos in someone else's cloud and passwords in another subscription again. When the price goes up, a film leaves the service or an account gets locked, there's nothing you can do.

A home lab fixes that. One small PC at home keeps your music, films, photos, passwords and files, and your phone reaches them from anywhere. The tools to do it have existed for years. The trouble is that putting them together means servers, containers, ports, certificates, DNS and a weekend of forum threads. If you've never opened a terminal, that's where it ends.

**Mythstead is for the people who stop there.** It's for anyone who wants their own media and data at home, on their own devices, without learning networking first.

## Who it's for

- People who are **tired of subscriptions** and would rather own their music and films.
- People who want their **photos and passwords at home**, not in someone else's cloud.
- People with **an old laptop or a mini PC** in a drawer and no idea what to do with it.
- People who've **looked at home labs before** and given up on the setup.

You don't need any technical knowledge. If you can unzip a file and answer a few questions, you can run Mythstead.

## How it was designed

Every decision came back to one question: **would someone who has never done this before get it working on the first try?**

**One installer, one go.** You unzip it, run one line and answer a few plain questions: which apps you want, where your films go, and a username and password. Setup does the rest: it gets the PC ready, installs every app, links them together, sets up backups and gives you a QR code for your phone. There's nothing to configure by hand afterwards.

**One home screen.** Olympus is where everything lives: what's playing, bills due, your smart home, how the PC is doing, and whether last night's backup worked. You never need to remember twelve addresses.

**Your phone, anywhere, with no router setup.** No port forwarding, no domain names and no certificates. Install one app on your phone, sign in, and your music and films are there on the bus or abroad.

**Plain English everywhere.** Error messages say what went wrong and what to do. A built-in self-test checks everything in about a minute and tells you in normal words if anything needs fixing. When something does need you, your phone gets an alert.

**It looks after itself.** Backups run every night, encrypted, to a drive or a cloud you choose. The PC's health, security and network are checked on their own. App updates come with a single "Update all" button.

**Drop files in, and they're sorted.** Put films and music in one inbox folder, named however they came, and Mythstead names them, files them and adds them to your library.

**Private by default.** Your music, films, photos, passwords, money and documents stay on your PC. Anything that goes online, such as lyrics, album covers or cloud backups, is off until you turn it on. Voice control works without the internet.

**No ongoing costs.** You pay once. There's no account with us, no monthly fee, and every 1.x update is free.

## How it was built

Mythstead was built by one person, out of frustration at how hard all this was to set up at home. It was designed and tested app by app on real machines, the kind people actually have:

- a mini PC running all day as a home server
- an everyday Linux desktop
- a Windows 11 PC

Each one was tested from a fresh install through to backups, restores, updates, uninstalls and moving to a new PC, until every step finished with a clean self-test.

Where proven open-source software already does the heavy lifting well, Mythstead uses it, set up and wired together for you: Navidrome under the music app, Jellyfin under the films, Vaultwarden under the passwords and others, all listed in [Under the hood](UNDER-THE-HOOD.md#standing-on-good-shoulders). Around that, the home screen, the music and film apps you use, the budget app, the document reader, voice control, the installer, backups and self-test are Mythstead's own.

## The names

Every app is named after a figure from Greek myth whose role fits the job: **Apollo**, god of music, plays your music; **Phantasos**, god of dreams, plays your films; **Cerberus** guards your passwords; **Mnemosyne**, goddess of memory, keeps your photos; and **Olympus**, home of the gods, holds them all.

**Mythstead** is myth + homestead: your own little Olympus at home.

## What's next

Mythstead keeps getting better through free updates, shaped by what people who use it ask for. See [CHANGELOG.md](CHANGELOG.md) for what's changed, and send ideas to **mythstead.help@pm.me**.
