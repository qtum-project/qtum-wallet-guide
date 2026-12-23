![Qtum Wallet sync troubleshooting guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# Qtum Wallet Not Syncing: How to Fix a Stuck Sync

Find where the sync stopped, clear the common causes and get blocks moving.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


Start any fix from the current software: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it before you change network or disk settings.

A stuck sync shows up as a block height that does not move for a long time. Most cases come from a dead peer connection, a full disk, a firewall rule or a slow reindex. Check each one in order, and keep the computer on while you test.

<!-- ARTICLE-BODY-BEGIN -->

## Find out where the sync stopped

A sync that sits on the same height or shows no progress for a long time is stuck. Note the block height and the time. Close the wallet, restart the computer if needed, open the wallet again and watch whether the height moves. A wallet that advances slowly is syncing; a wallet that does not move at all needs a fix.

## Fix network and peer problems

The wallet needs peers to download blocks. Check that the computer is online, that the firewall allows Qtum Core, and that the internet connection is stable. If the wallet reports no connections or very few peers, restart the wallet and wait a few minutes; restarting clears a dead peer list.

Before deeper fixes, update the software. You can <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">get the latest Qtum Wallet release</a> and install it, then reopen the wallet and check the progress again.

Disk space, memory and connection speed decide how long the sync takes. The <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-full-node-setup.md">Qtum Wallet full node setup guide</a> lists what a full node needs and how to plan the first sync.

## Check disk space and the data folder

A full sync needs room for the whole blockchain; an almost full disk stops progress. Free space, restart the wallet and watch the height again. If the wallet refuses to start, close it and confirm the data folder is readable and not on a disconnected drive.

While the sync is incomplete, a restored wallet can show zero in the balance. That is expected, and the <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-restore-zero-balance.md">zero balance after restore checks</a> explain how to confirm the cause once the sync finishes.

## When the reindex is the cause

Adding a QRC20 token triggers a reindex of the token index, and the wallet can look frozen for hours during the rebuild. Progress is slow but real. The <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-qrc20-reindex.md">reason behind the QRC20 reindex</a> explains what happens and how long it takes, so you can tell a rebuild from a failed sync.

## FAQ

### Does syncing move my QTUM?

No. Syncing only reads blockchain data. It is not a payment to another address, and a displayed balance can be incomplete while the wallet catches up.

### Why does the wallet show no peers?

A closed port, a firewall rule or a dropped connection can leave the peer list empty. Restart the wallet and check the network; most connections recover within minutes.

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

- [Qtum Wallet full node setup](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-full-node-setup.md)
- [Qtum Wallet zero balance after restore](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-restore-zero-balance.md)
- [Why a QRC20 token reindexes Qtum Wallet](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-qrc20-reindex.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
