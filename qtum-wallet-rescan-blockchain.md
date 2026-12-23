![Qtum Wallet rescan guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# How to Rescan the Qtum Blockchain After a Restore

Make the wallet read the chain again so every matching transaction appears.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


Update first so the rescan runs on the current format: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the current Qtum Wallet release</a> and install it.

A rescan makes the wallet read the blockchain again for the keys it already holds. It is the usual step after a restore, after importing a key, or when transactions that belong to your addresses do not appear. It does not change your keys and it does not move coins.

<!-- ARTICLE-BODY-BEGIN -->

## When a rescan helps

Run a rescan when the balance or the history looks incomplete after a restore, after a key import, or after moving wallet data between computers. It does not change your keys or move coins, so it is safe to repeat.

Do not run it on a hunch while the first sync is still going. Finish the sync, then check the balance before you start a rescan.

## Run a rescan in Qtum Wallet

Update first so the rescan uses the current wallet format and explain the steps that follow. You can <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">get the latest Qtum Wallet release</a> and install it over the old copy.

Close any other wallet window, then start the rescan from the wallet tools. The wallet re-reads the chain and the process can take a long time on a full node. Wait for it to finish before you decide the rescan failed.

Balances may stay empty during the scan and then appear when the matching block is reached. If the balance is still zero afterwards, the <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-restore-zero-balance.md">causes of a zero balance after restore</a> list the next checks.

On a pruned node some rescans cannot complete because the old blocks are not on disk. The <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-import-private-key-error.md">fix for the prune mode error -4</a> explains the full mode requirement and the resync that follows.

## Rescan compared with a full reindex

A rescan reads the blocks the node holds and rebuilds the wallet view. A reindex rebuilds the node's own database, which is a bigger job, and adding a QRC20 token can trigger one. A reindex can look like a stuck sync because progress moves slowly; the <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-not-syncing.md">stuck sync guide</a> tells the two apart.

Both jobs need the computer on and connected. Do not close the wallet partway through either process.

## After the rescan finishes

Check the transaction list, the balance and the date of the last entry. Record the result in your wallet notes. If you restored from a phrase, confirm once more that the recovery phrase is stored privately.

## FAQ

### Does a rescan move or spend my QTUM?

No. A rescan only reads chain data for your keys. It cannot send coins anywhere.

### How long does a rescan take?

It depends on how many blocks the node holds and on your disk speed. A full node on a slow disk can take many hours.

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

- [Qtum Wallet zero balance after restore](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-restore-zero-balance.md)
- [Fix the Qtum Wallet error -4 on key import](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-import-private-key-error.md)
- [Qtum Wallet not syncing: fix a stuck sync](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-not-syncing.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
