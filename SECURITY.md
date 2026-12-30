# Security

## Reporting a security problem
If you find a security problem in Mythstead, please **don't post it in public**. Email **mythstead.help@pm.me** with the subject `Mythstead security: <a few words>`, and include:
- what you found, and which app or part it affects
- how to reproduce it, if you can
- the Mythstead version (Olympus › Settings, or `mythstead status`)

You'll get a reply within a few days. Once a fix is ready, it goes out as a free update for everyone, and you'll be told first. If you'd like credit in the changelog, say so.

## How Mythstead is kept secure
- **Nothing is open to the internet.** Your devices reach the PC over a private, encrypted network between your own devices. There's no port forwarding and no public address.
- **Tested versions, with one exception.** Setup installs the exact versions that were tested. The apps that run in their own containers (passwords, photos, money, Drive, smart home and the others) stay pinned to those tested versions, and Mythstead updates move them on. Four programs update themselves to their own newest release when you press **Update all** in Olympus: Jellyfin (films), Navidrome (music), Tailscale and AdGuard Home (ad blocking). Nothing installs until you press the button. Security fixes for Mythstead itself go out as free updates.
- **A security check every 6 hours.** Talos looks at what's listening on the network and how the PC is set up, and explains anything unusual. It never changes anything by itself.
- **Encrypted backups.** Kronos encrypts every backup on your PC before it goes to a drive or a cloud.
- **One sign-in, and passwords stay yours.** Mythstead never sends your passwords anywhere, and support never asks for them.

## Supported versions
Security fixes are made for the latest 1.x version. Keep Mythstead up to date: Olympus tells you when an update is out.
