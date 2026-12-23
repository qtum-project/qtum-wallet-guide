![Qtum Wallet installation guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# How to Install Qtum Wallet on Windows macOS and Linux

Install the v30.4 desktop wallet and reach the first-run screen safely.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


Before the first start, <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the current Qtum Wallet release</a> and check its SHA-256 value against the release page.

Installation itself is short on all three platforms. The important part is what happens around it: verify the file, let the wallet sync, and create or restore your wallet in the right order. Qtum Wallet is a full node, so the first sync takes time and disk space whichever system you use.

<!-- ARTICLE-BODY-BEGIN -->

## Before you start the installer

Confirm three things first. Your system meets the requirements: Windows 10 (version 1909) or later on 64-bit, macOS 12 or later, or 64-bit Linux such as Ubuntu 20.04. The file you hold matches the platform and the version v30.4. The SHA-256 value matches the published value, as described in the <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-verify-download.md">Qtum Wallet download verification guide</a>.

The official files live on the <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">Qtum Wallet release page</a>, with one installer for each platform.

Close any older wallet window before you start, and keep a backup of your existing wallet file if you are upgrading. Plan for disk space for the blockchain, especially if you keep full history instead of prune mode.

## Install on Windows

Open Qtum-core-wallet-v30.4-win-setup.exe. If Windows SmartScreen shows a warning for the file, choose More info, check that the publisher and filename match the release page, and then choose Run anyway. Follow the setup steps and finish the wizard.

Start Qtum Core Wallet from the Start menu. On first launch the software offers to create a new wallet or restore an existing one. If you are new to the wallet, the <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-create-wallet.md">guide to creating a new Qtum wallet</a> explains each screen.

## Install on macOS

Open Qtum-core-wallet-v30.4-macos.dmg and drag Qtum Core Wallet to the Applications folder. On first launch, right-click the app in Applications and choose Open, then confirm the open dialog. macOS remembers the choice for later launches.

Open the wallet from Applications. If you are restoring instead of creating, stop on the first-run screen and read the restore guide before you continue, because creating an empty wallet first makes the restore harder to follow.

## Install on Linux

Extract Qtum-core-wallet-v30.4-linux.zip to a folder you control. The archive contains the Qtum Core graphical wallet program, qtum-qt. Make it executable with `chmod +x qtum-qt`, then start it with `./qtum-qt` from the same folder.

The wallet uses the same first-run flow as the other platforms. Before you stake or run a long sync, check disk space and network settings with the <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-full-node-setup.md">full node setup guide</a>.

## The first sync after installation

The wallet starts in sync mode and downloads the Qtum blockchain. Balances stay empty until the sync reaches the blocks that hold your coins. Keep the computer on and connected. A full sync can run for hours or days depending on hardware and connection speed; an SSD helps.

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
- [How to create a new Qtum wallet](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-create-wallet.md)
- [Qtum Wallet full node setup](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-full-node-setup.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
