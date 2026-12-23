![Qtum Wallet testnet guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# How to Connect Qtum Wallet to Testnet

Switch the desktop wallet to the public test network and test safely.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


Use the current software for the test: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it.

Testnet is a public test network that mirrors the main network rules without real value. Developers use it to deploy contracts, test wallet code and rehearse upgrades before mainnet. Testnet coins are free and carry no value.

<!-- ARTICLE-BODY-BEGIN -->

## Why developers use testnet

Testnet is a public test network that mirrors the main network's rules without real value. It lets you deploy contracts, test wallet code and rehearse upgrades with other developers before anything touches mainnet. Coins on testnet are free and carry no value.

Run the current release for the test: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it.

## Connect Qtum Wallet to testnet

Start Qtum Wallet with the testnet option. The wallet opens a separate testnet data folder, so your mainnet wallet and keys stay untouched. Create or restore a wallet on testnet as you would on mainnet, and wait for the node to sync the test chain.

If you prefer a private network where you control every block, <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-regtest.md">How to start a Qtum regtest network</a> covers the local setup.

## Get test coins and send a test payment

Testnet coins come from faucets that any developer can use; a faucet sends a small amount to your testnet address. Send a small payment to yourself, confirm it in the history and check the transaction on a testnet block explorer. Record the results in your notes.

## Rehearse a contract deploy on testnet

Deploy your contract to testnet after it works on regtest. The limits of contracts on Qtum are the same here as on mainnet; <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-smart-contracts.md">Qtum Wallet smart contracts and their limits</a> lists the rules.

Node storage is the same on testnet as on mainnet; the disk figures are in <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-full-node-setup.md">Qtum Wallet full node setup and disk planning</a>.

## Return to mainnet safely

Close the test wallet, start Qtum Wallet without the testnet option and confirm that the mainnet wallet opens with your real balances. Keep the test wallet and its keys separate from any mainnet backup notes.

## FAQ

### Can I send testnet coins to a mainnet address?

No. Testnet coins have no value and belong to a different network. A transaction on testnet cannot move coins on mainnet.

### Should I use the same recovery phrase on testnet and mainnet?

Keep them separate. Create a fresh wallet for testnet so test addresses and activity never mix with real funds.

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

- [How to start a Qtum regtest network](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-regtest.md)
- [Qtum Wallet smart contracts and their limits](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-smart-contracts.md)
- [Qtum Wallet full node setup](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-full-node-setup.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
