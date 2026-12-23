![Qtum QRC20 vs ERC20 guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# QRC20 vs ERC20 Tokens on Qtum

See what the two token standards share, where they differ and how to launch one.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


Native token support ships in the current wallet: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">Qtum Wallet release v30.4</a> is the version described here.

QRC20 follows the same general pattern as ERC-20 and adds balances, transfers and approvals to a Qtum contract. The difference is the chain underneath: Qtum runs an Ethereum-compatible virtual machine on top of a Bitcoin-style UTXO model. That shapes the gas rules, some opcodes and the limits on where a contract can send coins.

<!-- ARTICLE-BODY-BEGIN -->

## What QRC20 and ERC20 have in common

QRC20 follows the same general pattern as ERC-20, with functions for balances, transfers and approvals. Developers who know ERC-20 can usually reuse much of their tooling and knowledge, which is why contracts port between the two ecosystems with modest edits.

Both standards are handled by the current wallet: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> to hold QRC20 tokens.

## Where QRC20 differs on Qtum

Qtum runs smart contracts in an Ethereum-compatible virtual machine on top of a Bitcoin-style UTXO chain. The Account Abstraction Layer connects the two. Qtum uses its own gas model, some opcodes differ, and contracts can only send to and receive from pay-to-pubkeyhash (Q) addresses. Test a contract on a private network before mainnet.

The Account Abstraction Layer is the part that lets the virtual machine talk to the UTXO chain. Contract work in the wallet is covered in <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-smart-contracts.md">Qtum Wallet smart contracts and their limits</a>.

## Creating a QRC20 token

Start from a standard token pattern and keep the interface functions the same as the QRC20 standard unless you have a documented reason to change them. Write tests for transfers, approvals, insufficient balances and zero-value transfers. Deploy to regtest first, then testnet, then mainnet.

Adding a finished token to a node for wallet reading can trigger a token index build. The guide that shows how to <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-add-qrc20.md">add a QRC20 token to Qtum Wallet</a> covers the wallet side.

## Legacy ERC-20 QTUM is a different thing

The ERC-20 QTUM tokens issued on Ethereum during the 2017 token sale are not QRC20 tokens and are not the native coin. <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-legacy-erc20.md">Legacy ERC-20 QTUM tokens explained</a> sets out what those tokens are and the checks to make before any conversion offer.

## FAQ

### Can I send a QRC20 token to an ERC-20 address?

No. The two standards live on different blockchains. Send QRC20 tokens only to a Qtum address and ERC-20 tokens only to an Ethereum address.

### Do QRC20 tokens need QTUM for fees?

Yes. Network fees on Qtum are paid in QTUM, so keep a small QTUM balance when you move tokens.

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
- [Qtum Wallet smart contracts and their limits](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-smart-contracts.md)
- [Legacy ERC-20 QTUM tokens explained](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-legacy-erc20.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
