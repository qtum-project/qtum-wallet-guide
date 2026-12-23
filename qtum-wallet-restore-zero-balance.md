![Qtum Wallet zero balance after restore guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# Qtum Wallet Shows Zero Balance After Restore: How to Fix It

Work through the real causes of a zero balance, one check at a time.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


Begin with the software itself: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it so the checks below match the current wallet.

A restored wallet sometimes shows no balance even when the funds are still on the network. Most cases come down to one of five causes: an unfinished sync, a wrong word or file, a wallet format mismatch, a pruned node, or the wrong address. Work through them in order and do not change anything until you understand what you are changing.

<!-- ARTICLE-BODY-BEGIN -->

## Do not move anything yet

A zero balance after a restore worries people, but it usually means the wallet has not found or matched the transactions yet. Your coins are not gone just because the screen shows zero. Do not send funds, do not create a new wallet over the restored one, and do not delete the software or its data folder.

Start with the current software and install it over the old copy. You can <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">get the current Qtum Wallet release</a> from the official release page at any time.

## Check whether the sync has finished

The most common cause is an unfinished restore. Balances show zero while the wallet is still checking the chain, so look for the sync status and wait until the wallet reports that it is fully synced. If the percentage stops moving, restart the wallet and watch the progress again.

If the sync stalls repeatedly, the <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-not-syncing.md">fixes for Qtum Wallet not syncing</a> cover the network, disk and peer problems that delay the balance.

## Check the phrase and the wallet format

One wrong word in a seed phrase opens a different, empty wallet. Compare each word with your written copy and check spelling and order before you try again. If you restored from a backup file, confirm it came from the wallet that held the coins.

Some wallets store addresses differently. A phrase restored into a wallet type that uses a different address format can look empty. The <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-restore-seed-phrase.md">Qtum seed phrase restore steps</a> show the restore routes in the correct order.

## Rule out a pruned node and the wrong address

A pruned node may lack the older history needed to show every transaction. Switch to full mode or run the specific rescan that suits your restore; the <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-rescan-blockchain.md">guide to rescanning the Qtum blockchain</a> explains both cases.

Finally, look at every address in the wallet, not only the first one on the main screen. Coins can sit in addresses that the main view does not show. Compare the address list with your old records, and check the transaction history on a block explorer if you know the address. If the funds were moved earlier, the restored wallet will not show them.

## FAQ

### Can a restored wallet show zero while the sync is running?

Yes. A balance can read zero or partial until the wallet reaches the blocks that hold your coins. Wait for the sync to finish before you judge the restore.

### Should I delete the wallet and start again?

No. Keep the software, the data folder and the current wallet in place. Removing them can hide the clue that explains the zero balance.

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

- [Restore an old Qtum wallet from a seed phrase](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-restore-seed-phrase.md)
- [Qtum Wallet not syncing: fix a stuck sync](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-not-syncing.md)
- [Rescan the Qtum blockchain after a restore](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-rescan-blockchain.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
