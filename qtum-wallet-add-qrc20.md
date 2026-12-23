![Qtum Wallet QRC20 token guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# How to Add a QRC20 Token to Qtum Wallet

Add a token contract, check its details and plan for the first index build.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


For token support on the current format, <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it before you add anything.

A QRC20 token lives at a contract address on the Qtum network. Adding it to Qtum Wallet takes one address and one confirmation. Two things make the task longer: the wallet must be synced, and the first token add starts a token index build that can run for hours.

<!-- ARTICLE-BODY-BEGIN -->

## What you need before adding a token

A QRC20 token lives at a contract address on the Qtum network. To add it to the wallet you need that contract address and the number of decimals the token uses; the token website or the project documentation lists both. Never copy a contract address from an unsolicited message.

The wallet must be synced before the token shows a balance. If your node is still catching up, finish the sync first; the <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-full-node-setup.md">Qtum Wallet full node setup guide</a> covers the sync.

Start from the current release, because token support and the index stay current. You can <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">get the official Qtum Wallet release</a> and install it over the old copy.

## Add the token contract to Qtum Wallet

1. Open Qtum Wallet and find the add token option in the token list.
2. Paste the contract address, then let the wallet read the name, symbol and decimals.
3. Compare those details with the official token page before you confirm.
4. Confirm, and the token appears in the list with a zero balance until coins arrive.

## The reindex that follows a new token

Adding a token for the first time makes the node build a token index, which can run for hours. The wallet can look frozen during the rebuild. The article on <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-qrc20-reindex.md">why adding a QRC20 token reindexes Qtum Wallet</a> explains what the node rebuilds and how long it takes.

Plan the add for a time when you do not need the wallet. The index is built once; later token adds and normal sends do not trigger the same full rebuild.

## When the token balance stays empty

Check the contract address again, confirm the wallet is synced and confirm that the tokens were sent on the Qtum network rather than another chain. A token sent on the wrong network will not appear here.

If you are unsure how QRC20 differs from ERC-20, the comparison of <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-qrc20-vs-erc20.md">QRC20 vs ERC20 tokens on Qtum</a> covers the standards.

## FAQ

### Why does the token show zero after I add it?

The token balance reads from the chain once the wallet is synced and the index is built. It stays zero until tokens arrive at your addresses on the Qtum network.

### Can I add any token by contract address?

Only tokens that follow QRC20 on the Qtum network. Check the contract address on the official token page before you confirm.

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

- [Why a QRC20 token reindexes Qtum Wallet](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-qrc20-reindex.md)
- [QRC20 vs ERC20 tokens on Qtum](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-qrc20-vs-erc20.md)
- [Qtum Wallet full node setup](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-full-node-setup.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
