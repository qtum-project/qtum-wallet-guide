![Qtum Wallet private key import error guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# Qtum Wallet Private Key Import Fails: Fix Error -4

Clear the pruned node error and import your key on a full node.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


Run the current build for the import: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it before you retry the command.

Error -4 on a key import means the wallet is running in pruned mode and does not hold the old blocks it needs to find the coins behind that key. The key itself is fine. The fix is to switch the node to full mode, sync the complete chain, and then import the key again.

<!-- ARTICLE-BODY-BEGIN -->

## What error -4 means on a pruned node

When a wallet runs in pruned mode it keeps only recent blocks. Importing a private key needs the older history to find the coins behind that key, so the software refuses the command with error -4 and explains that the key cannot be imported while the node is pruned.

Nothing is lost by the failed import. The wallet did not accept the key, so there is no partial state to clean up.

## Turn off pruned mode and resync

Update to the current software first: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it.

Then switch the node from pruned mode to full mode as described in the <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-pruned-mode.md">Qtum Wallet pruned mode guide</a> and let the node sync the full chain.

The sync needs free disk space for the whole blockchain and a steady connection. Keep the computer on until the sync completes, because stopping partway slows the next start.

## Import the key the right way

With a fully synced, unpruned node, run the same import again. The wallet reads the chain for coins that belong to the key and adds them to the balance. If transactions still do not appear, a scan of the chain can help: <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-rescan-blockchain.md">rescan the Qtum blockchain</a> and wait for it to finish.

Never paste a private key into a website, chat or support message. Enter it only into your own wallet on your own computer. Genuine staff never ask for keys.

## The simpler route for most people

If you hold a recovery phrase rather than a single key, restore the wallet from the phrase instead. The <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-restore-seed-phrase.md">seed phrase restore guide</a> covers the correct order of steps and the sync that follows.

Keep a backup of the wallet after the import succeeds, so a later disk problem does not repeat the work.

## FAQ

### Why does importprivkey say the node is pruned?

Pruned nodes do not keep old blocks, and a key import needs them to find the coins. The message reports a limit of pruned mode, not a problem with the key.

### Can I import a key on a pruned node at all?

No. Switch to a full node and sync first, then run the import on the unpruned wallet.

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
- [Rescan the Qtum blockchain after a restore](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-rescan-blockchain.md)
- [Restore an old Qtum wallet from a seed phrase](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-restore-seed-phrase.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
