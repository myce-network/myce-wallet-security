![MYCE WALLET checksum guide](assets/myce-wallet-guide-article-banner.png)

# MYCE Wallet Checksum: Verify a Download with SHA-256

Compare the published SHA-256 value with your file before you run the installer.

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


<a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">Get the current MYCE WALLET release</a> from the myce-network GitHub account, where each file carries a published SHA-256 value.

A SHA-256 checksum is a fingerprint of a file. Run the check command for your platform, then compare the printed value with the published value for the same file name. When the two match, the file is complete and official. When they differ, delete the file and download it again.

<!-- ARTICLE-BODY-BEGIN -->

## Why the checksum matters

A download can be cut short by a weak connection or replaced by a file from a fake site. The SHA-256 value catches both cases. The published values live on the MYCE WALLET release page, next to the official download link for each platform.

Compare the value regardless of where the file came from. Even a file from a friend or a mirror should match the published value before you run it.

## Run the check on your platform

The install section below gives the exact check command for Windows, macOS and Linux. On Windows the command reads the file and prints a 64-character value; on macOS and Linux the command does the same in the terminal. The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-download.md">MYCE WALLET download guide</a> explains which of the three files you need.

Read the printed value from start to end and compare it with the published value for the same file name. The check takes seconds and works offline.

## When the values match

A match means the file is unchanged from the official build, so you can run the installer and continue. The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-setup.md">MYCE WALLET setup guide</a> covers the first launch, the wallet creation and the wallet.dat backup.

For the current version, the <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-v3-0-5.md">MYCE WALLET v3.0.5 release details</a> lists the three files: the Windows EXE, the macOS DMG and the Linux ZIP. Each file has its own value, so use the one for the file you downloaded.

## When the values differ

A mismatch means the file is not the published file. Delete it from your Downloads folder and download it again from the official release page. If the second download also fails the check, stop and do not run the file; open an issue in the myce-network GitHub account with the file name and the value you saw.

Never continue with a mismatched installer because a video or a message told you to skip the check. That is exactly the step a fake copy wants you to skip. Download the file again only from the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">current MYCE WALLET release</a>, not from a mirror or a message.

## FAQ

### What is a SHA-256 checksum?
A long value that acts as a fingerprint of a file. Any change to the file changes the value, so a match proves the file is the published one.

### Do I need to check the file again after an update?
Yes. Every new release has new files and new values on the MYCE WALLET release page. Check each installer before you run it.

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
- [MYCE WALLET download guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-download.md)
- [MYCE WALLET v3.0.5 release details](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-v3-0-5.md)
- [MYCE WALLET setup guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-setup.md)
- [Get the current MYCE WALLET release](https://github.com/myce-network/myce-desktop-wallet/releases/latest)
