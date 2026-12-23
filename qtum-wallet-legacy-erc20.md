![Qtum legacy ERC-20 tokens guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# Legacy ERC-20 QTUM Tokens: What Holders Can Do

Identify the 2017 ERC-20 tokens, check the contract and avoid fake swaps.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


The native coin lives in the current wallet: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the current Qtum Wallet release</a> to hold, send and stake QTUM.

Some holders still have QTUM tokens issued on Ethereum during the 2017 token sale. Those ERC-20 tokens are separate from the native QTUM coin. The announced migration took place in 2017, the conversion window is closed, and Qtum Wallet has no self-serve conversion for the old tokens. What remains useful is the history, the contract check and the list of scams to avoid.

<!-- ARTICLE-BODY-BEGIN -->

## What the 2017 ERC-20 QTUM tokens were

During the 2017 token sale, QTUM was issued as an ERC-20 token on Ethereum. Mainnet launched on 13 September 2017 and native QTUM replaced those tokens for the network. The legacy ERC-20 tokens still exist on Ethereum, but they are separate from the native coin and they do not stake or pay Qtum network fees.

The native coin is the one the current wallet holds and stakes: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the current Qtum Wallet release</a> to create a wallet for QTUM.

If you are new to the network, <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-what-is.md">What Qtum Wallet is and what it does</a> introduces the coin and the wallet.

## Can you convert legacy ERC-20 QTUM today

Qtum announced a token swap for 4 October 2017, and the conversion window closed after that migration. There is no self-serve conversion inside Qtum Wallet, and the bridge that works from the Qtum side does not take the ERC-20 tokens. Dated announcements are history, not instructions for a transfer today.

Check any conversion offer directly through the project's public community channels. Never send tokens based only on an unsolicited message or an old announcement.

## Check the contract before you act

The legacy 2017 ERC-20 QTUM contract on Ethereum has the address 0x9a642d6b3368ddc662CA244bAdf32cDA716005BC. Verify the address yourself on a block explorer and compare the name, symbol, decimals and total supply before you interact with any token that claims to be QTUM. Only the contract address confirms identity.

The difference from the token standard used on Qtum is covered in <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-qrc20-vs-erc20.md">QRC20 vs ERC20 tokens on Qtum</a>.

## Scams that target legacy token holders

Fake conversion services are the most common threat. They promise a fixed-rate swap from legacy tokens to native QTUM, often with urgency. Some ask you to connect a wallet, approve a transaction or type your recovery phrase. Do not do any of these things; genuine staff never ask for a phrase, key or password and never message you first.

The warning signs of fake sites and files are collected in <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-fake-download.md">How to spot a fake Qtum Wallet download</a>.

## FAQ

### Is QTUM an ERC-20 token?

Native QTUM is the coin of the Qtum blockchain, not an ERC-20 token. Only the old 2017 sale tokens on Ethereum use the ERC-20 standard.

### Where can I swap legacy ICO QTUM tokens?

There is no conversion route inside Qtum Wallet. Ask through the project's public channels before you trust any service that offers one, and never send tokens or a recovery phrase to an unsolicited offer.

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

- [QRC20 vs ERC20 tokens on Qtum](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-qrc20-vs-erc20.md)
- [How to spot a fake Qtum wallet download](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-fake-download.md)
- [What Qtum Wallet is and what it does](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-what-is.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
