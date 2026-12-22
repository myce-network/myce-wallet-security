![MYCE WALLET security checklist guide](assets/myce-wallet-guide-article-banner.png)

# MYCE Wallet Security Checklist: Ten Habits That Protect YCE

A short checklist you can finish in ten minutes and repeat every month.

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


<a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">Install the current MYCE WALLET release</a> from the official page as the first item on the list.

A secure MYCE WALLET rests on a few plain habits: an offline wallet.dat backup, a strong password stored apart from the file, a current release checked by SHA-256, no sharing of recovery words and no downloads from messages. Run this checklist after setup, after every update and whenever someone contacts you about your wallet.

<!-- ARTICLE-BODY-BEGIN -->

## Backup and password habits

Make a backup with Wallet > File > Backup Wallet after setup and after big changes, and keep two dated copies offline. Store the password in a separate place from the backup file and never in the same folder or the same computer note. The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-backup.md">MYCE WALLET backup guide</a> covers where to save the file and how to name the copies.

Change the password if you ever typed it on a page you are not sure about, and use a different password for each computer you restore the wallet on. The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-password.md">MYCE WALLET password guide</a> shows the steps.

## Download and update habits

Download only from the myce-network GitHub release page and check the SHA-256 value before you run the file. Install updates as they appear so the wallet matches the chain rules. Never run a wallet file shared in a message, a video or a comment.

Keep the system clock on automatic time and keep several gigabytes free on the wallet drive. Those two settings prevent most sync and startup problems.

## Contact and phishing habits

Treat every message that asks for your wallet.dat file, password, recovery words or a "verification" payment as a scam. MYCE support never asks for those items, and no genuine person needs them to help you. Do not install remote-access software because a caller asks. The <a href="https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-phishing.md">MYCE WALLET phishing guide</a> lists the signs of a fake page or message.

Before you trust a link, reach the release page yourself through the myce-network GitHub account. Do not use search ads or links in comments.

## Recovery and monthly review habits

Test your restore once on a spare computer so you know the backup opens your wallet. After any move to a new computer, delete the old copy of the wallet from the machine you stop using. Once a month, check that the wallet is on the current version, that the last backup is recent and that the password still lives apart from the file.

Finish the checklist by opening the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">current MYCE WALLET release</a> and confirming the version in the About window.

## FAQ

### How often should I back up my wallet?
After setup, after large changes and about once a month. Two dated copies offline cover a damaged file.

### Is it safe to keep the wallet on one computer only?
A computer can fail or be lost. An offline wallet.dat backup makes the wallet portable to a new machine when that happens.

<!-- ARTICLE-BODY-END -->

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


## Related guides
- [MYCE WALLET backup guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-backup.md)
- [MYCE WALLET password guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-password.md)
- [MYCE WALLET phishing guide](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-phishing.md)
- [Install the current MYCE WALLET release](https://github.com/myce-network/myce-desktop-wallet/releases/latest)
