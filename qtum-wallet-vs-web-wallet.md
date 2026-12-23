![Qtum Core wallet vs web wallet guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# Qtum Core Wallet vs Web Wallet: Which to Use

Compare the desktop full node wallet with the browser wallet by task.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


The desktop option is the current release: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download Qtum Core Wallet v30.4</a> and install it if the comparison points to the full node.

Qtum offers more than one way to hold and move QTUM. Qtum Core Wallet is the desktop full node wallet: it downloads and checks the chain, keeps keys on your computer, and gives you the most control. The web wallet runs in a browser, needs no download and suits quick sends, receives and balance checks. Pick the one that matches how you plan to use the coins.

<!-- ARTICLE-BODY-BEGIN -->

## Core wallet and web wallet at a glance

| Task | Qtum Core Wallet (desktop) | Qtum Web Wallet (browser) |
| --- | --- | --- |
| Install | Desktop app for Windows, macOS and Linux | Runs in the browser, no download |
| Keys | Stored on your computer | The web service must be reachable to use it |
| Node | Full node with your own view of the chain | No full node |
| Hardware wallet | Desktop app for full node tasks | Ledger hardware wallet support |
| Best for | Staking, QRC20 tokens, swaps, development | Quick sending, receiving and balance checks |

## When the desktop wallet is the right choice

Choose Qtum Core Wallet when you want your own full node, staking from your own machine, QRC20 token handling, swaps or contract work. The node checks every block, so the wallet gives you the most control over your keys.

The current desktop release is the one to install: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">Qtum Core Wallet v30.4</a> is the build described in this guide.

Disk space is the trade-off; <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-full-node-setup.md">Qtum Wallet full node setup</a> explains the space and sync planning.

## When the web wallet or Electrum fits better

The web wallet suits quick sends, receives and balance checks on a computer without the disk for a node. It depends on the web service being available, so type the official address yourself or use a bookmark. Qtum Electrum is a light wallet with Ledger and Trezor support; for most people it is a companion to the desktop wallet rather than a replacement.

Installers and links come from official sources only; the <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-download.md">Qtum Wallet download guide</a> lists the desktop files.

## Other wallets and official checks

If a site or app calls itself a Qtum wallet and is not listed by the project, treat it as a fake. The checks are in <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-fake-download.md">How to spot a fake Qtum Wallet download</a>.

## FAQ

### Is the web wallet a full node?

No. The web wallet runs in a browser and relies on a service for chain data. Qtum Core Wallet runs a full node on your computer.

### Can I store QTUM safely in either wallet?

Both keep your funds under your control when used from the official address. For large balances and long-term storage, a hardware wallet or a full node wallet on a computer you control is the stronger choice.

### Why does Qtum Electrum fail to connect with an SSL certificate error?

Electrum is a separate light wallet with its own servers. A certificate warning means the client cannot validate the server it reached; update the client and try another server from its list. Do not enter your recovery phrase into any website that claims to fix the connection.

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

- [Qtum Wallet download for each platform](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-download.md)
- [Qtum Wallet full node setup](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-full-node-setup.md)
- [How to spot a fake Qtum wallet download](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-fake-download.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
