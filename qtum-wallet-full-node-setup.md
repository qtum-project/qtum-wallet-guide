![Qtum Wallet full node setup guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# Qtum Wallet Full Node Setup: Disk Space and Sync

Plan the machine, pick full or pruned storage and run a node that stays in sync.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


Get the verified build first: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the Qtum Wallet release</a> and check its checksum before you start the node.

Qtum Wallet is a full node wallet, so every install downloads and checks the Qtum blockchain. The node gives you your own view of balances and transactions and supports staking and smart contracts. It needs disk space, memory, bandwidth and time for the first sync.

<!-- ARTICLE-BODY-BEGIN -->

## Plan the machine and the disk

A full node downloads and checks every block of the Qtum chain. It needs disk space for the chain, enough memory, a network connection and time for the first sync. The chain grows over time, so check current figures in the release notes before you pick a machine. Use an SSD where you can, because disk speed shapes the sync.

Install the current software first: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the Qtum Wallet release</a> and verify its checksum before you start.

## Choose full or pruned storage

A full node keeps every block and can answer any historical query. A pruned node keeps recent blocks only and saves disk space, but some operations such as key import need the full chain. Plan the choice before the first sync so you do not have to start over.

The trade-offs are set out in the <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-pruned-mode.md">pruned mode guide for Qtum Wallet</a>, including the error that appears when you import a key on a pruned node.

## Start the node and watch the first sync

Open Qtum Wallet after the install. The node connects to peers and begins downloading blocks. Expect many hours or several days on a modest connection; a large chain on a slow disk takes longer. Keep the machine on and connected while it runs, because stopping partway slows the next start.

If the height stops moving for a long time, treat it as a sync fault and follow the <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-not-syncing.md">Qtum Wallet sync troubleshooting steps</a> rather than waiting blindly.

## Run a node that stays healthy

Keep the computer on and up to date. A node that is often offline falls behind the network, and staking or application calls fail while the node is out of sync. Leave disk space free for growth and check the wallet after each update.

If you develop on Qtum, a separate test network keeps experiments away from real funds. The <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-testnet.md">guide to connecting Qtum Wallet to testnet</a> shows how to start the wallet on testnet.

## FAQ

### How much disk space does a full node need?

It depends on the current chain size and on whether you keep full history. Check the release notes for the current figure, and leave extra space for growth.

### How long does the first sync take?

It can take many hours or days depending on CPU, disk speed, memory and connection. An SSD and a stable connection shorten it.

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

- [Qtum Wallet pruned mode explained](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-pruned-mode.md)
- [Qtum Wallet not syncing: fix a stuck sync](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-not-syncing.md)
- [How to connect Qtum Wallet to testnet](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-testnet.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
