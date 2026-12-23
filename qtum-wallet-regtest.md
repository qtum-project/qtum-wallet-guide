![Qtum Wallet regtest setup guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# How to Start a Qtum Regtest Network

Run a private Qtum network on your machine and test contracts for free.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


For local development, start from the current build: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it.

Regtest is a private version of the Qtum network that runs on your own machine. Blocks are created on demand, coins have no value and nothing you do there touches mainnet. It is the first place to test a contract, wallet code or integration before real funds are involved.

<!-- ARTICLE-BODY-BEGIN -->

## What regtest is good for

Regtest is a private version of the Qtum network that runs on your own machine. It lets you create blocks on demand and test contracts, wallet code and integrations without connecting to the public chain or spending real QTUM. Nothing on regtest affects mainnet, and the coins on it have no value.

Use the current build for development: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it.

## Start a regtest network with Qtum Wallet

Qtum Wallet includes regtest mode. Start the wallet with the regtest option, then create a new wallet for the test network so your mainnet keys stay separate. Generate blocks on demand as your test needs them; the coins you earn on regtest are for testing only.

A regtest network is isolated and does not show how the public network behaves under load, with real peers or with real fees. For that closer rehearsal, move to testnet next.

## Test a contract before mainnet

Deploy to regtest first. Check the deployment transaction, the contract address and the balances of the accounts you expect. Record the address and the transaction ID in your project notes.

Contract limits are the same on regtest and mainnet; <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-smart-contracts.md">Qtum Wallet smart contracts and their limits</a> lists them.

## Move from regtest to testnet

When the contract behaves, deploy on the public test network using the <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-testnet.md">guide to connecting Qtum Wallet to testnet</a>.

If the node runs out of disk during experiments, the options are in <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-full-node-setup.md">Qtum Wallet full node setup and disk planning</a>.

## FAQ

### Is regtest the same as testnet?

No. Regtest is a private network on your machine where you create blocks on demand. Testnet is a public test network shared with other developers.

### Are regtest coins worth anything?

No. Regtest coins have no value and cannot be moved to mainnet.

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

- [Connect Qtum Wallet to testnet](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-testnet.md)
- [Qtum Wallet smart contracts and their limits](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-smart-contracts.md)
- [Qtum Wallet full node setup](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-full-node-setup.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
