![Qtum Wallet pruned mode guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# Qtum Wallet Pruned Mode: What It Saves and Costs

Cut disk use for the full node and learn which tasks prune mode blocks.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


Use the current build for any node change: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it before you touch the settings.

Pruned mode lets Qtum Wallet keep only recent blocks instead of the whole chain. It saves a lot of disk space and keeps staking and sending working. The cost is older history: some operations, such as importing a private key, need a full node and fail on a pruned one.

<!-- ARTICLE-BODY-BEGIN -->

## What pruned mode keeps and drops

A full node stores every block from the start of the chain. Pruned mode stores only recent blocks and removes the older ones, which cuts disk use a lot. Your wallet still holds your keys and your balance, and the node still checks new blocks against the network rules.

The saving is real, and so is the limit: the node no longer holds the oldest history. Plan for that before you switch, especially if you develop or import keys.

## Enable pruned mode in Qtum Wallet

Update to the current build first with the <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">latest Qtum Wallet release</a>. Set the prune option in the node settings, restart the wallet and let it apply the change. Reducing an existing full node takes time because the node trims old blocks as it runs.

Free disk space and the savings you get depend on the limit you set. The <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-full-node-setup.md">full node setup guide</a> covers the disk planning for both modes.

## The price you pay later

A pruned node cannot import private keys, because the import needs old blocks to find the coins. The command fails with error -4; the <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-import-private-key-error.md">fix for the Qtum Wallet error -4</a> explains how a full resync solves it.

Some restores and full rescans also need the complete chain. If you expect to rescan old history, read about <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-rescan-blockchain.md">rescanning the Qtum blockchain</a> before you prune.

## FAQ

### Does pruned mode affect my balance or keys?

No. Your keys stay in the wallet and your balance is read from the blocks the node holds and downloads. Pruned mode changes stored block history, not ownership.

### Can I switch back to a full node?

Yes. Turn pruned mode off and let the node download the full history again. The sync takes time and needs free disk space.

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
- [Fix the Qtum Wallet error -4 on key import](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-import-private-key-error.md)
- [Rescan the Qtum blockchain after a restore](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-rescan-blockchain.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
