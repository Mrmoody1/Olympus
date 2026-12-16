# Help, troubleshooting and reporting problems

Most problems have a quick fix, and Mythstead can usually tell you what it is. Start at the top and work down.

**On this page:** 1 First steps · 2 Common problems · 3 Windows · 4 Reporting a problem · 5 Ideas · 6 Known issues · 7 Before you ask

---

## 1. First steps

**Look at Olympus first.** A red dot next to an app means it isn't answering. A yellow box at the top means something needs you, and it usually has a **Fix it** button. Argus (drive health), Iris (network) and Talos (security) explain their own problems in plain words, with the fix.

**Then run the self-test.** It checks everything in about a minute (apps, accounts, music filing, backups and phone addresses) and says what to do about anything wrong:

```bash
mythstead selftest
```

On Windows, open **Mythstead** from the Start menu's Terminal list (or type `wsl -d Mythstead` in a terminal), then run the same command.

**Other handy commands:**

```bash
mythstead status          # what's running (● running  ○ stopped), with addresses
mythstead logs <app>      # why an app stopped, for example: mythstead logs apollo
mythstead fix             # repairs phone addresses that weren't ready during setup
mythstead rollback        # puts the previous version back after an update
```

---

## 2. Common problems

### My phone can't open the apps
1. Is **Tailscale on** on the phone, signed in to the **same account** as the PC?
2. Is the PC on and awake?
3. The first time you open each address, it can take up to a minute to set up its security certificate. Try again.
4. Check Olympus for a yellow box and press **Fix it**, or run `mythstead fix` on the PC.

### My phone can't load any websites while Tailscale is on
Aegis (ad blocking) answers your phone's web lookups, so if the PC is off, nothing loads.
- **Right now:** in the Tailscale app, turn off **Use Tailscale DNS**. Websites load again, without ad blocking.
- **For good:** run `mythstead aegis-switch` once on the PC. Aegis then steps aside by itself whenever the PC is off.

### YouTube still shows adverts
YouTube serves adverts from the same addresses as its videos, so no network ad blocker can stop them. Use Firefox with the free uBlock Origin add-on for YouTube. Aegis still blocks adverts and trackers everywhere else.

### A film or song didn't get filed
Anything Mythstead can't work out stays in the inbox, untouched. Nothing is ever deleted.
- **Films:** rename it like `Film Name (2014).mkv`. **Shows:** `Show Name S01E02.mkv`. It's picked up within 5 minutes.
- **Songs with no details:** press **Say what it is** in Olympus (the best guess is filled in), or type the artist once in the **File all** box above several songs.
- **A song filed wrongly:** fix its details in Apollo (⋯ › Edit details).

### New films or songs don't show up
Click **Scan for new media** in Olympus.

### I forgot a password
- **Your Mythstead account:** it's on your emergency kit.
- **Cerberus master password:** it can't be reset by anyone, by design. It's on your emergency kit.
- Still locked out of an app? Email support and we'll walk you through it.

### An app says "not running"
Run `mythstead selftest`: it names the app and says what to do. Restarting the PC fixes most cases. If it's still stopped, `mythstead logs <app>` shows why: send that with a report.

### Backups say there's a problem
The usual causes are an unplugged or full backup drive. Olympus › Kronos shows the last good backup and where it went. `mythstead backup` runs one now and shows any error.

### Koofr (or another cloud) won't connect
- Use an **app password** from the cloud's settings, not your account password.
- Confirm your email with the cloud first.
- After a few wrong tries, Koofr pauses sign-ins for about an hour. Wait, make a fresh app password, and try once.

### Voice control doesn't work
- On a phone, open the apps on their **https://…ts.net** address: browsers only allow the microphone on secure pages.
- Allow the microphone for the page, then pick the right one in **Settings › Voice** and press **Test**.
- It plays the wrong thing? Say the kind too: "play the **album** Discovery", "put on the **film** Dune".

### The PC is slow, hot or nearly full
Open **Argus** and **Performance** in Olympus. Clean-up only clears things it can rebuild, never your files, and asks first.

### After moving to a new PC
Olympus lists what's left under **Settings › PCs › Finish moving**, and **Settings › Phone** shows each app's old and new address. If a command says "That's this PC", you ran it on the old PC: run it on the new one.

### I'd like to start again
`mythstead uninstall` removes Mythstead but keeps your media, backups and app data. Installing again picks your data back up.

---

## 3. Windows (beta)

- **"Windows protected your PC":** click **More info**, then **Run anyway**. Mythstead isn't signed with a paid certificate yet.
- **"Virtualisation is switched off":** restart into the BIOS (usually F2, F10, Del or Esc), turn on *Intel VT-x* or *AMD SVM / AMD-V*, save, and run Mythstead Setup again.
- **Olympus won't open after a restart:** sign in to Windows and wait a few seconds. If it still won't open, run **Mythstead Setup** from the Start menu. It repairs things without losing anything.
- **Antivirus:** Mythstead is tested with Windows Defender. Other antivirus programs can block setup. Pause it, run Mythstead Setup again, then turn it back on.
- **My phone can't reach it when I'm out:** the PC must be awake. Check **Settings › System › Power**.
- **Docker Desktop** can be installed alongside Mythstead. If Olympus ever says Docker Desktop has taken over, run Mythstead Setup again.

---

## 4. Reporting a problem

Still stuck, or found a bug or crash? A report tells us exactly what happened on your PC, so we can fix it for you and for everyone else in the next update. It takes about two minutes.

### Make a report
```bash
mythstead report
```
On Windows: `wsl -d Mythstead -- mythstead report`. The report is also copied to your Desktop.

It saves **one plain-text file** in your home folder, called `mythstead-report-<date>.txt`, containing the self-test, your Mythstead version, the PC's details, which apps are running, and the end of the setup and update logs.

**Nothing private is in it.** Passwords, keys, tokens, email addresses and your Tailscale network name are taken out before it's saved. Open it and have a look first if you like.

**Setup stopped before it finished?** From the unzipped download folder, run `python3 tools/report.py`. If that doesn't work either, send `~/.mythstead/install.log` instead.

### Send it
Email **mythstead.help@pm.me** with the report attached, or message [Mythstead on Patreon](https://www.patreon.com/mythstead).

- **Subject:** `Mythstead problem: <a few words>`, for example `Mythstead problem: films don't play on my phone`
- **Tell us:**
  1. What you were doing (installing, updating, watching a film…)
  2. What you expected to happen
  3. What happened instead. Copy any error message word for word, or add a screenshot.
  4. Whether it happens every time or only sometimes

### Crashes and freezes
If an app freezes or a page goes blank, note the time it happened, then run `mythstead report` as soon as you can. The logs near that time are what we need most. If the whole PC froze, restart it first, then make the report.

### Never send
Your passwords, backup password, keys, tokens or emergency kit. **Support will never ask for them.**

### What happens next
Every report is read. You'll get a reply with a fix if there's one already. If it's a new bug, it goes on the list for the next update, and you'll be told when the fix is out. Fixes are listed in the [CHANGELOG](CHANGELOG.md).

Please report problems by email rather than in public here, because reports contain details about your PC.

---

## 5. Ideas and requests

Something you'd like Mythstead to do, or an app you'd like added? Email **mythstead.help@pm.me** with the subject `Mythstead idea: <a few words>`. Every idea is read, and the popular ones shape the next versions.

---

## 6. Known issues

Problems we know about and are working on. Check here before reporting.

| Issue | Affects | Workaround | Fixed in |
|---|---|---|---|
| Setup's memory warning is cautious on 4 GB PCs | Small PCs | It's a warning only. Leave out voice control and investments, and add them later if the PC copes | Planned for 1.1 |
| The firewall is off by default on Linux Mint, so the self-test warns | Linux Mint | Talos gives a safe command to turn it on that keeps your home devices working | Planned for 1.1 |
| Windows 10 hasn't been tested | Windows 10 | Windows 11 is recommended. If you try Windows 10, please send a report | Testing planned |
| Olympus won't open while another VPN is on (Proton VPN, NordVPN and others). Tailscale may say "DNS unavailable" | Any PC or phone running a second VPN | Turn the other VPN off, or use its split tunneling to leave out the Tailscale app and the addresses `100.64.0.0/10` | Not a Mythstead fault |

---

## 7. Before you ask

**Is my data sent anywhere?** No. Your media, photos, passwords, money and documents stay on your PC. See "What leaves your PC" in the [README](README.md).

**Will an update delete my stuff?** No. Updates keep your settings and data, and `mythstead rollback` puts the previous version back.

**Does it need the internet?** Only to install, to update, and for your phone to reach the PC when you're away from home. At home, music, films and voice control work without it.

**Can I move it to a new PC later?** Yes. Mythstead has a guided move that brings your library and settings across.

**Is support included?** Yes. Support is included with your purchase, with no time limit.
