![Qtum Wallet guides and how-tos](assets/qtum-wallet-core-staking-swap-download-hub-banner.png)

# Qtum Wallet Guide: Download, Install, Backup and Node Help

24 practical guides for Qtum Core Wallet on Windows, macOS and Linux.

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


> Every guide starts from the current release and ends with a wallet that works.

## What the Qtum Wallet guides cover

This repository collects the wallet side of Qtum Core Wallet in one place. The guides start with the first download, the file check and the installer, then move to the first-run wallet, its recovery phrase, the backup file and the passphrase. They continue with restores, a zero balance, rescans and sync problems, and with the full node settings that matter on a small disk.

Later groups cover QRC20 tokens, the reindex that can follow a token add, the difference between QRC20 and ERC-20, the history of the 2017 ERC-20 QTUM tokens and the smart contract tools. Each guide is a single task, written with the menu names and commands you see in the application. The project page holds the installer files and their SHA-256 values; the release page holds the same files for every platform.

## Download, verify and update

- [What Qtum Wallet is and what it does](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-what-is.md) introduces the application, the full node and the network it checks.
- [Qtum Wallet download for Windows, macOS and Linux](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-download.md) lists the official installer for each platform.
- [Verify a download with SHA-256](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-verify-download.md) shows the command that compares the file with the published value.
- [Install Qtum Wallet](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-install.md) walks through the installer on each of the three platforms.
- [Spot a fake Qtum Wallet download](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-fake-download.md) lists the warning signs of lookalike pages and files.
- [Update Qtum Wallet](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-update.md) explains how to back up first and install the new release over the old one.

## Create, protect and restore your wallet

- [Create a new Qtum Wallet](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-create-wallet.md) covers the first run and the recovery phrase shown during setup.
- [Back up your Qtum Wallet](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-backup.md) saves the wallet file and the recovery phrase in the right order.
- [Encrypt Qtum Wallet with a passphrase](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-encrypt.md) adds the passphrase that protects the wallet file.
- [Restore a wallet from the seed phrase](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-restore-seed-phrase.md) brings a wallet back on a new computer.
- [Zero balance after a restore](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-restore-zero-balance.md) lists the checks in the order that finds the cause fastest.

## Sync, rescan and run a full node

- [Qtum Wallet full node setup](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-full-node-setup.md) covers disk space, connections and the first sync.
- [Qtum Wallet not syncing](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-not-syncing.md) gives the fixes for a block height that stops moving.
- [Rescan the blockchain in Qtum Wallet](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-rescan-blockchain.md) explains the rescan options and when to use them.
- [Qtum Wallet pruned mode](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-pruned-mode.md) shows how prune mode cuts disk use and what it changes.
- [Fix a private key import error](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-import-private-key-error.md) explains error -4 and the path out of it.

## Tokens, contracts and development modes

- [Add a QRC20 token to Qtum Wallet](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-add-qrc20.md) shows the steps and the details a token needs.
- [Qtum Wallet QRC20 reindex](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-qrc20-reindex.md) explains the token index rebuild that follows some token adds.
- [QRC20 vs ERC20 tokens on Qtum](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-qrc20-vs-erc20.md) explains how the two token standards differ on Qtum.
- [Legacy ERC-20 QTUM tokens explained](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-legacy-erc20.md) explains the 2017 token sale tokens and the closed conversion window.
- [Qtum Wallet vs web wallet](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-vs-web-wallet.md) compares the desktop wallet with the browser option.
- [Qtum Wallet smart contracts](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-smart-contracts.md) covers the contract tools and the limits to design around.
- [Qtum Wallet regtest setup](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-regtest.md) creates a private test network on your machine.
- [Connect Qtum Wallet to testnet](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-testnet.md) puts the wallet on the public test network.

## Fixes for common wallet errors

Many symptoms end at an old build, so install the current release first. A wallet that does not sync is covered by the full node guide and the naming of the sync fixes; a balance that stays empty after a restore is covered by the zero balance checks and the rescan guide; a token that does not appear is covered by the token add guide and the reindex guide. A locked or confused wallet after an update is covered by the update guide and the backup guide.

## Questions people ask

### Do I need a backup before I update?

Yes. Save a fresh wallet backup and confirm the recovery phrase before you install a new version. The update guide puts the backup first for that reason.

### Why does the balance show zero after a restore?

The chain may still be syncing or the wallet may need a rescan. The zero balance guide and the rescan guide cover both cases.

### Why does a QRC20 token not appear after I add it?

The token details must be exact and the node must be synced. The token add guide covers the details, and the reindex guide explains the rebuild that shows balances.

### Can I test the wallet without spending real QTUM?

Yes. Regtest gives you a private network with free blocks, and testnet gives you a public test network. Both guides explain the setup.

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


## About this guide repository and license

This repository holds the 24 wallet guides for Qtum Core Wallet. The application is published in [qtum-wallet](https://github.com/qtum-project/qtum-wallet) under the MIT license. Companion guides live in [qtum-staking-guide](https://github.com/qtum-project/qtum-staking-guide) and [qtum-swap-guide](https://github.com/qtum-project/qtum-swap-guide).
