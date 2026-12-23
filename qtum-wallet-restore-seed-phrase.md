![Qtum Wallet seed phrase restore guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# How to Restore an Old Qtum Wallet from a Seed Phrase

Bring an old wallet back with its recovery phrase, in the right order.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


For the restore itself, start from the verified build: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it before you open the restore screen.

A restore takes three decisions: which backup you hold, whether you need the full chain, and how you will wait for the sync. Do them in the right order and the wallet finds your coins; skip a step and a restored wallet can show a zero balance even when your funds are safe.

<!-- ARTICLE-BODY-BEGIN -->

## Before you type the phrase

Restoring means typing your recovery phrase, so work on a computer you control and away from anyone who can see the screen. Never type the phrase into a website, email, chat or support request. Genuine staff never ask for it.

Use the current software for the restore: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it. Do not restore into an old version, because older software may not understand the current chain.

Decide how much of the chain you need. A full node keeps every block; a pruned node keeps recent data to save disk space. Choose before you begin so you do not start over.

## Restore from a recovery phrase

Open Qtum Wallet and choose the option to restore from a recovery phrase. Enter the words in the exact order you saved them and check each word against your written copy before you confirm. A single wrong word opens an empty wallet, so compare slowly.

Then let the wallet sync. Restoration needs the software to check the chain, and balances can show zero or partial until the sync finishes. If the figure stays at zero after the sync completes, the <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-restore-zero-balance.md">checks for a zero balance after restore</a> walk through the likely causes.

## Restore from a backup file

If you saved a wallet backup file, choose the option to import a wallet file and select the copy from the folder where you stored it. Keep an unmodified copy of the file in a second place before you import, in case the import needs to run again. A backup from a different wallet opens an empty balance even when the file is valid.

## When the restore needs a deeper scan

Some restores need a rescan to find every transaction that belongs to your keys. The guide to <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-rescan-blockchain.md">rescanning the Qtum blockchain</a> shows how the rescan works and when to use it.

Once the balance is visible, add a passphrase to the restored wallet so the keys on disk are protected. <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-encrypt.md">Encrypt the restored Qtum Wallet</a> with the steps in that guide.

## When you do not have the phrase

A recovery phrase cannot be rebuilt from the wallet software or from a transaction history. If you only have a backup file, the import path above is your route. If a service offers to recover a phrase for a fee, treat the offer as a scam and do not send funds or files.

## FAQ

### What is the difference between a seed phrase and a private key?

A seed phrase is a list of words that rebuilds the whole wallet and its addresses. A private key controls one address. Keep both secret, because no legitimate service ever asks for either.

### Can I recover a wallet without a recovery phrase?

You can restore from a wallet backup file if you saved one. Without a phrase or a file there is nothing the software can rebuild, and no service can do it for you.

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
- [Rescan the Qtum blockchain after a restore](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-rescan-blockchain.md)
- [Encrypt your Qtum Wallet with a passphrase](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-encrypt.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
