![MYCE WALLET compromised wallet guide](assets/myce-wallet-guide-article-banner.png)

# MYCE Wallet Compromised: Steps to Secure Your YCE Now

What to do first when a wallet, computer or recovery phrase is exposed.

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


<a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">Get a clean copy of the current MYCE WALLET release</a> on a computer you trust before you move funds.

A compromised wallet means someone else may hold your password, your wallet.dat file, recovery words or a private key. Act in order: stop using the exposed computer, create a fresh wallet on a clean machine, send your YCE to the new wallet and make a new backup. Do not open remote-access tools and do not accept "help" from anyone who contacts you.

<!-- ARTICLE-BODY-BEGIN -->

## Stop and isolate the wallet

Close MYCE WALLET on the computer you think is exposed and disconnect it from the internet. Do not open files from the suspicious message, do not install anything it suggests and do not let anyone connect to the computer remotely. If a remote-access program is already installed, treat every password and every wallet secret on that computer as known to someone else.

Do not reuse the old password anywhere.

## Create a new wallet on a clean computer

Use a computer that was not exposed. Download the installer from the official release page, check its SHA-256 value and install it. Create a new wallet with a new password and a new wallet.dat file. The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-restore.md">MYCE WALLET restore guide</a> explains the opposite move; here you want a new wallet, not the old file.

Wait for the new wallet to sync fully before you count it as ready.

## Move your YCE to the new wallet

From the clean computer, open the new wallet, copy its receiving address and check it on the screen. Then send your YCE from the old wallet to the new address, if you still have access to the old wallet. The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-send-yce.md">MYCE WALLET send guide</a> walks through address checks and confirmation. If someone else already moved the coins, the chain record shows the outgoing transaction; a confirmed send cannot be reversed.

After the move, take a fresh backup of the new wallet with Wallet > File > Backup Wallet and store it offline.

## Lock down the habits that let it happen

Use the <a href="https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-security-checklist.md">MYCE WALLET security checklist</a> for the long list: password in a separate place, backup offline, no recovery words in chats and no downloads from messages.

Read the <a href="https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-phishing.md">MYCE WALLET phishing guide</a> so you recognise the next attempt before you click.

Tell the myce-network GitHub account about the fake page or message that caused it. Always take new versions from the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">current MYCE WALLET release</a>.

## FAQ

### Someone has my wallet password. Can I keep the wallet?
Create a new wallet with a new password on a clean computer and move your YCE there. A password that was shared is no longer safe.

### Can a stolen transfer be reversed?
No. A confirmed MYCE transaction cannot be reversed, so the priority is moving the rest of your balance to a wallet you control.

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
- [MYCE WALLET restore guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-restore.md)
- [MYCE WALLET phishing guide](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-phishing.md)
- [MYCE WALLET security checklist](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-security-checklist.md)
- [Get a clean copy of the current MYCE WALLET release](https://github.com/myce-network/myce-desktop-wallet/releases/latest)
