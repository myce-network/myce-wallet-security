![MYCE WALLET phishing guide](assets/myce-wallet-guide-article-banner.png)

# MYCE Wallet Phishing: Spot Fake Pages and Messages

Recognise a phishing page or message, check the real source and report it fast.

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


<a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">Start from the official MYCE WALLET release</a>; a phishing page is always a fake copy of a real one.

Phishing is a fake page, email or message that copies MYCE to take your wallet details. It asks you to type a password, recovery words or a private key, or to install a "new" wallet file. The real MYCE has no login page and asks for none of those items. When a message arrives, open the myce-network GitHub account yourself instead of clicking its link.

<!-- ARTICLE-BODY-BEGIN -->

## How a phishing page looks

A phishing site copies the logo, colours and wording of a real page and adds a form that asks for your password or recovery words. The address in the browser bar differs from the real one by a letter or a domain ending. Do not type anything into such a form. Close the tab and reach the real release page from the myce-network GitHub account.

Downloads from a phishing page are the other half of the trick. The file may carry the MYCE name, so check SHA-256 values on every file instead of trusting the page. The <a href="https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-checksum.md">MYCE WALLET checksum guide</a> shows the two-minute check.

## Spot a phishing message

Phishing messages arrive by email, chat, social media and comments. Common signs: a deadline, a warning that your wallet will be closed, an offer of free YCE, a request to "verify" the wallet, a link that looks almost right, or a sender claiming to be MYCE support. Real MYCE never asks for your wallet.dat file, password, recovery words or a fee for support.

Read the <a href="https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-scam.md">MYCE WALLET scam guide</a> for the full list of what real support never asks for.

## What to do after you click or type

Close the page and do not send anything else. If you typed a password, change it from the wallet on a clean computer. If you typed recovery words or a private key, treat the wallet as open: create a new wallet on a clean computer and move your YCE there. The <a href="https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-compromised.md">MYCE WALLET compromised wallet steps</a> list the order of actions.

Then report the page or message to the myce-network GitHub account so other holders see it. Include the link and a short description, and never include wallet files or personal details.

## Report and block

Send the message to your email or chat spam filter, block the sender and tell the people you know about it with a screenshot that shows no personal details. For the wallet itself, always install from the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">current MYCE WALLET release</a> and keep a fresh wallet.dat backup offline.

## FAQ

### Does MYCE send emails asking me to verify my wallet?
No. MYCE has no login page or wallet verification. A message that asks for a wallet check is phishing.

### I clicked a phishing link but typed nothing. Am I safe?
Yes, clicking alone does not expose your wallet. Do not enter anything on the page, close it and report the link.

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
- [MYCE WALLET scam guide](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-scam.md)
- [MYCE WALLET compromised wallet steps](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-compromised.md)
- [MYCE WALLET checksum guide](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-checksum.md)
- [Start from the official MYCE WALLET release](https://github.com/myce-network/myce-desktop-wallet/releases/latest)
