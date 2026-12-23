![Qtum Wallet QRC20 reindex guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# Why Adding a QRC20 Token Reindexes Qtum Wallet

Understand the token index build and keep the wait as short as possible.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


Run the current build before you add a token: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it.

Adding a QRC20 token for the first time makes the full node build an index for that token contract. On a large chain that rebuild takes time and the wallet can look frozen. The rebuild is normal for a full node; it is not a fault and not a sign that the token is wrong.

<!-- ARTICLE-BODY-BEGIN -->

## Why a new token starts a reindex

A full node keeps an index that answers token queries. When you add a QRC20 token the node builds the token index for that contract, and on a large chain that takes time. The rebuild is normal, and it is the price of a complete node rather than a light wallet.

Use the current build for the add, because the index format follows the release. You can <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">get the latest Qtum Wallet release</a> before you start.

## What you see in the wallet during the rebuild

The interface can freeze or reply slowly while the index builds, and the sync bar may look stuck. Progress moves in steps rather than smoothly. Leave the wallet open and the computer on; closing the program partway only delays the finish.

The correct steps for the add are in the walkthrough that shows how to <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-add-qrc20.md">add a QRC20 token to Qtum Wallet</a>.

## Make the wait shorter

An SSD shortens the rebuild a lot, because the node reads and writes the whole index. Free disk space, close heavy programs and avoid running a full chain sync at the same time.

The token standard behind the index is covered in <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-qrc20-vs-erc20.md">QRC20 vs ERC20 tokens on Qtum</a>. The index exists because the node tracks token balances separately from coin balances.

## When it is not a reindex

A wallet that shows no progress and no disk activity is more likely a sync fault than a rebuild. The <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-not-syncing.md">fixes for Qtum Wallet not syncing</a> help you tell the two apart.

## FAQ

### How long does the reindex take after adding a token?

It depends on chain size and disk speed. On a slow hard disk it can run for many hours; an SSD makes it much shorter.

### Will the reindex run again on every start?

No. The index is built once for the token. Later starts reuse it, and only a new reindex request or another new token starts the work again.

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

- [Add a QRC20 token to Qtum Wallet](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-add-qrc20.md)
- [QRC20 vs ERC20 tokens on Qtum](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-qrc20-vs-erc20.md)
- [Qtum Wallet not syncing: fix a stuck sync](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-not-syncing.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
