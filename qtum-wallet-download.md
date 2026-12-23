![Qtum Wallet download guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# Qtum Wallet Download for Windows macOS and Linux

Get the official Qtum Wallet installer for your computer from the release page.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


The safe starting point is the project release page: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">open the current Qtum Wallet release</a> and pick the file that matches your operating system.

Qtum Wallet ships as one release with three installers: an EXE setup file for Windows, a DMG package for macOS and a ZIP archive for Linux. The current release is v30.4. Every file on the release page has a published SHA-256 value, so you can confirm the download is complete and unchanged before you run it.

<!-- ARTICLE-BODY-BEGIN -->

## Pick the right file for your system

<a href="https://github.com/qtum-project/qtum-wallet/releases/latest">Open the Qtum Wallet release page</a> to see every v30.4 file and its checksum. Each platform has one file in release v30.4:

| Platform | File | Format |
| --- | --- | --- |
| Windows | Qtum-core-wallet-v30.4-win-setup.exe | EXE installer |
| macOS | Qtum-core-wallet-v30.4-macos.dmg | DMG package |
| Linux | Qtum-core-wallet-v30.4-linux.zip | ZIP archive |

Supported systems are Windows 10 (version 1909) or later on 64-bit, macOS 12 or later, and 64-bit Linux such as Ubuntu 20.04 or a matching distribution. Do not substitute a file for another platform: an installer built for a different system will not run correctly.

## Where official downloads come from

Every installer for Qtum Wallet is published on the project release page. The project does not send installers as email attachments or chat files. If someone offers you a copy of the wallet through a message, a video description or an unlisted mirror, do not run it. <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-fake-download.md">How to spot a fake Qtum Wallet download</a> lists the warning signs in detail.

Before you run any file, confirm that the version on the page is v30.4 and that the filename matches the table above.

## What happens after the download

Save the file to a folder you control, such as your Downloads folder, and wait until the browser reports that the transfer is complete. A partial download can look finished in the file list and still fail to install.

Then check the file against the published value. The <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-verify-download.md">Qtum Wallet SHA-256 verification steps</a> show the exact command for Windows, macOS and Linux.

Once the value matches, move on to the <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-install.md">Qtum Wallet install steps</a> for your platform.

## Upgrade or fresh install

The same files serve both a first install and an update from an earlier version. Before you update, back up your wallet file and make sure you still know your recovery phrase. Keep the old backup after the update; it is your fallback if anything goes wrong.

<!-- ARTICLE-BODY-END -->

## How to install Qtum Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe">Qtum-core-wallet-v30.4-win-setup.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `b091d53fc58ca068aa64ef01049272c0032e9c5d1d38c78614a16843d50fc1b6`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg">Qtum-core-wallet-v30.4-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `4c3fca43b54e53c2c54d6da160bffa74b25db37e1e75a5e93e83a697f9cb0fc5`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip && unzip -o app.zip && chmod +x qtum-qt && ./qtum-qt
```

Manual install:
1. Download <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip">Qtum-core-wallet-v30.4-linux.zip</a>.
2. Extract the archive.
3. Run `qtum-qt`.

Check the download: run the command below and compare the result with `c829fc912f44b5fcbed773c273f776046687086ce42dc06c65ec481f9e41636e`.

```bash
sha256sum app.zip
```


## Related guides

- [Verify a Qtum Wallet download with SHA-256](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-verify-download.md)
- [How to install Qtum Wallet on each platform](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-install.md)
- [How to spot a fake Qtum wallet download](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-fake-download.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
