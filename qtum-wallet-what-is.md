![Qtum Wallet overview guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# What Is Qtum Wallet and What Does It Do?

Qtum Wallet is the desktop wallet and full node for the Qtum network.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


Start with the current software: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it before you create or restore a wallet.

Qtum Wallet is the public name for Qtum Core Wallet, a desktop application for Windows, macOS and Linux. It stores QTUM and QRC20 tokens, runs a full node that checks the blockchain, and signs every transfer on your own computer. The same program also stakes QTUM, swaps supported assets and gives developers a place to test smart contracts.

<!-- ARTICLE-BODY-BEGIN -->

## Qtum Wallet in plain terms

Qtum Wallet keeps your keys on your own computer. It does not create an online account and it does not hold your coins for you. The application is a full node, so it downloads and checks the Qtum blockchain and gives you your own view of balances and transactions. That design is why the first start needs disk space and a sync, and why balances are checked against the chain rather than against a company server.

The current build is Qtum Core Wallet v30.4. You can <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-download.md">get the official wallet installer</a> for each supported platform from the project release page.

Staking, swapping and development modes all run in the same program, so one install covers every task in this guide. Use the <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">current Qtum Wallet release</a> to get the features described here.

## What you can do with the wallet

The wallet covers daily holding tasks and network tasks in one program:

- Send and receive QTUM and QRC20 tokens.
- Stake QTUM from your own wallet and help produce blocks.
- Swap QTUM, BTC and USDT on the supported networks.
- Create and interact with smart contracts.
- Run a pruned node to save disk space, or run testnet and regtest for development.
- Use SegWit addresses in legacy p2sh-segwit and native bech32 formats.

If earning rewards is your goal, the <a href="https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-wallet-staking.md">guide to staking QTUM in Qtum Wallet</a> walks through the unlock step and the network requirements.

## How it relates to the rest of Qtum

Qtum is a public proof-of-stake blockchain that combines Bitcoin's transaction model with an Ethereum-compatible virtual machine. QTUM is the native coin of that network, not a fund or a share. The Defiance Quantum ETF also uses the ticker QTUM on stock markets, and it has no link to this blockchain or to this wallet. If you came here looking for the network, the coins or the desktop software, you are in the right place.

The project also offers a browser wallet and a light wallet called Qtum Electrum. The <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-vs-web-wallet.md">Qtum Core wallet vs web wallet</a> comparison explains which job each one does best. Block explorers such as qtum.info let you look up any transaction or address without asking for keys.

## FAQ

### Is QTUM a cryptocurrency?

Yes. QTUM is the native coin of the Qtum blockchain. It pays network fees, it is used for staking and it takes part in network governance. It is a digital asset, not a fund, a share or a bank deposit.

### Is Qtum the same as the QTUM ETF?

No. The Defiance Quantum ETF trades under the ticker QTUM and holds shares in quantum computing and AI hardware companies. It does not hold Qtum coins and it gives you no role in the Qtum network.

### Is Qtum safe?

Qtum's software is open source and the code and release history are public. No blockchain or wallet is free of risk. Keep your recovery phrase private, verify every download against the published SHA-256 value and use only official addresses.

### Is Qtum still active in 2026?

Yes. The Qtum network runs on proof of stake with regular maintenance releases, and Qtum Core Wallet v30.4 is the current desktop release. The code and release history are public on the project GitHub account.

### What is the Qtum block explorer?

qtum.info is the block explorer for the Qtum network. You can look up transactions, blocks and addresses there. A block explorer never asks for your recovery phrase or private key.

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
- [Qtum Core wallet vs web wallet](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-vs-web-wallet.md)
- [How to stake QTUM in Qtum Wallet](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-wallet-staking.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
