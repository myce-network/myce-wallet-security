![MYCE WALLET security guides](assets/myce-wallet-guide-hub-banner.png)

# MYCE WALLET Security Guides: Scams, Checksums and Backups

Six guides that keep your YCE and your wallet.dat file away from impostors.

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


> Security starts before the install: check the SHA-256 value of every file and keep your wallet.dat backup offline.

## What the MYCE WALLET security guides cover

This repository holds the safety pages for MYCE WALLET holders. One group deals with downloads and files: how to verify a release with SHA-256, how to treat the wallet.dat backup and what recovery words are for. The other group deals with people: how a fake MYCE page or message looks, what real support never asks for and what to do when a wallet or computer is exposed.

The guides follow one simple idea. Your YCE is protected by the keys in your wallet.dat file, so anyone who receives that file, your password or your recovery words can take the coins. No support channel, website or recovery service needs any of those items, and no genuine request ever asks for a fee to unlock your wallet. Read each page with that rule in mind.

The pages name the current release and its three installers so you can compare what you download with what the myce-network GitHub account publishes. The current version is v3.0.5, and every file has a published SHA-256 value on the [MYCE WALLET release page](https://github.com/myce-network/myce-desktop-wallet/releases/latest).

## Verify every download before you run it

The [MYCE WALLET checksum guide](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-checksum.md) explains how a SHA-256 check works and what a mismatch means. The file value and the published value must match for the same file name; when they differ, delete the file and download it again from the official release page.

## Protect wallet.dat and your recovery words

The [MYCE WALLET seed phrase safety guide](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-seed-phrase.md) explains what recovery words are, where they never belong and how to restore a wallet the safe way from wallet.dat. The [MYCE WALLET security checklist](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-security-checklist.md) gathers the habits that take ten minutes to set up and protect a wallet for good.

## Spot scams and phishing messages

The [MYCE WALLET scam guide](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-scam.md) shows how a fake download looks and lists what real support never asks for. The [MYCE WALLET phishing guide](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-phishing.md) shows how to recognise a fake page or message, what to do after you click and how to report it through the myce-network GitHub account.

## Recover from a compromised wallet

The [MYCE WALLET compromised wallet steps](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-compromised.md) set the order of actions when a password, a backup file or recovery words are exposed: stop, create a new wallet on a clean computer, move your YCE there and take a fresh backup.

## What to send when you report a problem

When you report a fake page, a fake message or a suspicious download, send only what other holders need to recognise it: the link, the text of the message and the file name of any download. Do not attach your wallet.dat file, a screenshot of your balance, your password or any recovery words. The myce-network GitHub account is the single official place for these reports, and a real maintainer never replies with a request for your keys or a fee.

If your own wallet was exposed, act first and report second. Moving your YCE to a fresh wallet on a clean computer matters more than any reply, because a confirmed transaction cannot be reversed by anyone.

## Questions readers ask

### What do I do if a message asks for my recovery words?
Do not reply and do not type the words anywhere. The [MYCE WALLET seed phrase safety guide](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-seed-phrase.md) explains why no genuine request needs them.

### How do I check a file before I install it?
Run the SHA-256 check command for your platform and compare the printed value with the published value. The [MYCE WALLET checksum guide](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-checksum.md) shows the check.

### Someone copied my wallet.dat file. What now?
Treat the wallet as open, create a new wallet on a clean computer and move your YCE there. The [MYCE WALLET compromised wallet steps](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-compromised.md) give the order.

### Does MYCE support call or email me for a wallet check?
No. MYCE has no login page and no wallet verification. The [MYCE WALLET scam guide](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-scam.md) lists the signs of a fake contact.

## How to install MYCE WALLET

### Windows
Quick install (CMD, PowerShell or Git Bash):

```cmd
curl.exe -fLo setup.exe https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe
powershell.exe -NoProfile -Command "Start-Process ./setup.exe"
```

Manual install:
1. Download <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe">myce-wallet-v3.0.5-windows.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with the SHA-256 value on the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">MYCE WALLET release page</a>.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg">myce-wallet-v3.0.5-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with the SHA-256 value on the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">MYCE WALLET release page</a>.

```bash
shasum -a 256 setup.dmg
```

### Linux
Manual install (no quick install command for this file):
1. Download <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip">myce-wallet-v3.0.5-linux.zip</a>.
2. Extract the ZIP archive to a folder you control.
3. Open the extracted folder and start the MYCE WALLET program.

Check the download: run the command below and compare the result with the SHA-256 value on the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">MYCE WALLET release page</a>.

```bash
sha256sum myce-wallet-v3.0.5-linux.zip
```


## About and license

These guides describe safety practice for MYCE WALLET, the official desktop wallet for the MYCE (YCE) chain in the myce-network GitHub account. The written pages in this repository follow the project documentation under the MIT license of the main repository; read the LICENSE file there for the full terms.
