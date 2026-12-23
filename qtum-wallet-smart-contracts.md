![Qtum Wallet smart contracts guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# Qtum Wallet Smart Contracts and Their Limits

Deploy and interact with contracts on Qtum, and design around its rules.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


For contract tools, run the current build: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it.

Qtum Wallet includes the tools to create and interact with smart contracts on the Qtum network. Qtum runs an Ethereum-compatible virtual machine on a UTXO chain through the Account Abstraction Layer, so Solidity contracts usually port with small changes. A few rules of the EVM layer on Qtum are worth knowing before you deploy.

<!-- ARTICLE-BODY-BEGIN -->

## What Qtum Wallet offers contract developers

Qtum Wallet includes the tools to create and interact with smart contracts on the Qtum network. Qtum runs an Ethereum-compatible virtual machine on a UTXO chain through the Account Abstraction Layer, so Solidity contracts usually port with small changes.

For contract tools, run the current build: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it.

## The limits to design around

The README lists four limits. EVM contracts can only send to and receive from pay-to-pubkeyhash (Q) addresses. Contracts cannot be created with an initial coin endowment. Event data is read with the searchlogs or record-logopcodes features. A contract cannot be sent coins without executing the contract.

Token contracts follow the QRC20 pattern; the standards and differences are in <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-qrc20-vs-erc20.md">QRC20 vs ERC20 tokens on Qtum</a>.

## Deploy a contract without risking coins

Test on a private network first. The <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-regtest.md">step-by-step Qtum regtest setup</a> creates a network on your machine where blocks are free.

Then deploy on testnet with the <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-testnet.md">guide to connecting Qtum Wallet to testnet</a> before you go to mainnet.

Keep keys out of source code and do not deploy with keys stored in plain text on a shared machine. Use a hardware wallet or a dedicated key process for mainnet contracts.

## Check the contract before you trust it

When someone sends you a contract to interact with, check the contract address and the function you are calling before you confirm. Never approve a contract you cannot read, and never enter a recovery phrase to unlock a contract action.

## FAQ

### Can a Qtum contract receive coins from any address?

No. EVM contracts can only send to and receive from pay-to-pubkeyhash (Q) addresses because of a limit in the EVM layer.

### Do I need a full node to deploy a contract?

You need a synced wallet with contract support. The desktop wallet gives you the full node and the contract tools in one program.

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
- [How to start a Qtum regtest network](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-regtest.md)
- [How to connect Qtum Wallet to testnet](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-testnet.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
