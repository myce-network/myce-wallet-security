![MYCE WALLET seed phrase safety guide](assets/myce-wallet-guide-article-banner.png)

# MYCE Wallet Seed Phrase: Safety Rules and Recovery

What recovery words are for, where they never belong and how to keep them safe.

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


<a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">Use the current MYCE WALLET release</a> and keep your backup file private; no one needs your recovery words to help you.

Recovery words, also called a seed phrase, are a backup of a wallet in word form. On MYCE WALLET the restore file is wallet.dat, saved with Wallet > File > Backup Wallet, and it must be treated with the same care. Never enter recovery words or a private key on a website, in a chat, in an email or in a support form. No genuine service asks for them.

<!-- ARTICLE-BODY-BEGIN -->

## What recovery words and wallet.dat both are

Both hold the secret that controls your YCE. A seed phrase is a list of words that rebuilds a wallet; the MYCE WALLET backup is the wallet.dat file. Anyone who holds either one can take your coins. That is why both belong on offline storage you control and never in an email, a cloud note or a photo gallery.

The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-backup.md">MYCE WALLET backup guide</a> shows how to create wallet.dat and how to store it. Keep the password in a separate place from the backup and the words.

## Where recovery words never belong

Never type recovery words or a private key into a website that asks you to "validate" or "restore" a wallet, and never send them to a support chat, an email or a phone caller. A request for words or a private key is always an attempt to take your coins, whatever the page or the message says. Close the page and do not reply.

The <a href="https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-phishing.md">MYCE WALLET phishing guide</a> shows how to report a fake page and how to check a link before you click it.

## Restore your wallet the safe way

To move your wallet to a new computer, restore the wallet.dat file on a machine you control and let it sync. You do not need to type words into any website. The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-restore.md">MYCE WALLET restore guide</a> covers the move from the download to the first balance check.

If someone already saw your words or your backup file, treat that wallet as open and move your YCE to a new wallet you create on a clean computer.

## Write down a plan for the worst case

Decide today where the backup file lives, where the password lives and who can reach either one if you are unavailable. Store a printed backup only in a locked place away from the computer. Then test the restore once on a spare computer so you know the file opens your wallet.

Keep the wallet on the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">current MYCE WALLET release</a> and never install a copy shared by a message or a video.

## FAQ

### Does MYCE WALLET support recovery with words?
Treat wallet.dat as the restore file. Never paste recovery words or a private key into a website, a chat message or a support form.

### Someone has my seed phrase. What now?
Move your YCE to a new wallet on a clean computer at once, then stop using the wallet that was exposed.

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
- [MYCE WALLET phishing guide](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-phishing.md)
- [MYCE WALLET restore guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-restore.md)
- [Use the current MYCE WALLET release](https://github.com/myce-network/myce-desktop-wallet/releases/latest)
