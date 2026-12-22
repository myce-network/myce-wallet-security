![MYCE WALLET scam guide](assets/myce-wallet-guide-article-banner.png)

# MYCE Wallet Scam: Spot Fake Support, Downloads and Sites

Tell a real MYCE WALLET from a fake and protect your YCE from impostors.

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


<a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">Use only the official MYCE WALLET release</a> from the myce-network GitHub account.

Fake MYCE pages, apps and support accounts aim to take your YCE. They ask for your wallet.dat file, your password, recovery words or a "verification" payment. Nobody from MYCE asks for any of those items. Download only from the official release page, check its SHA-256 value, and report any fake message from the GitHub account.

<!-- ARTICLE-BODY-BEGIN -->

## How a fake download looks

A fake site or video offers a wallet file from a link that is not the myce-network GitHub account. The file may carry the MYCE name and logo. Download the installer only from the release page of myce-desktop-wallet, and compare the SHA-256 value from the MYCE WALLET release page with the command in the install section below before you run it.

The <a href="https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-checksum.md">MYCE WALLET checksum guide</a> explains how the check works in two minutes. If the value does not match the published value for the same file name, delete the file.

## What real support never asks for

MYCE support never asks for your wallet.dat file, your password, your private keys or any recovery words. Real support does not ask you to send YCE to a "verification" address or to a "safe" wallet, and it does not ask you to install remote-access software. A message, call or page that asks for one of these is not from MYCE, however official it looks.

The <a href="https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-seed-phrase.md">MYCE WALLET seed phrase safety guide</a> shows how to answer a message that asks for recovery words: stop, do not reply, and report it.

## How to contact support and report a scam

Use the myce-network GitHub account as the single official point of contact. Open an issue in the main repo or the explorer repo with a short description and the exact text of the message you received. Do not include personal details, wallet files or any secret in the report.

MYCE does not operate a phone line, a Telegram bot or a "recovery" service for your wallet. Any channel that offers to unlock your wallet, recover coins for a fee or speed up a withdrawal is a scam.

## If a scam message reaches you

Do not click links in it, do not reply and do not share a screenshot that shows your balance, addresses or personal details. Move your YCE to a wallet you control if you already shared wallet information, following the <a href="https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-compromised.md">MYCE WALLET compromised wallet steps</a>.

For phishing sites and messages, the <a href="https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-phishing.md">MYCE WALLET phishing guide</a> shows how to report them and what to do after a click.

Keep the wallet on the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">official MYCE WALLET release</a> and get every new version from the same release page.

## FAQ

### Is MYCE WALLET legit?
The official wallet is published in the myce-network GitHub account with MIT-licensed source code and published SHA-256 values. Check the file before you install it and stay away from copies from any other source.

### Someone on social media says they can recover my lost YCE. Should I trust them?
No. No recovery service can unlock a wallet or reverse a transaction. A person who asks for a fee to recover YCE is trying to steal from you.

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
- [MYCE WALLET checksum guide](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-checksum.md)
- [MYCE WALLET phishing guide](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-phishing.md)
- [MYCE WALLET seed phrase safety guide](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-seed-phrase.md)
- [Use only the official MYCE WALLET release](https://github.com/myce-network/myce-desktop-wallet/releases/latest)
