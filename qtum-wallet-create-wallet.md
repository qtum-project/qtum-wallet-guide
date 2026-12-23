![Qtum Wallet new wallet guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# How to Create a New Qtum Wallet

Create a fresh Qtum wallet, save its recovery phrase and protect it with a passphrase.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


Use the verified build for this: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">get the current Qtum Wallet release</a> and install it before you set up a new wallet.

A new wallet takes a few minutes of careful work: choose the create option, write down the recovery phrase exactly as shown, confirm the words when the wallet asks, and set a passphrase. The phrase is the master key to the wallet, so treat it like cash and keep it offline.

<!-- ARTICLE-BODY-BEGIN -->

## Create or restore, not both

On first launch Qtum Wallet asks whether to create a new wallet or restore an existing one. Choose create only when you want a brand-new wallet with new addresses. If you are bringing back coins from an old wallet, stop here and use the restore path instead.

Use only the current software for a new wallet, so the first-run screens match this guide: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download Qtum Wallet v30.4</a> and install it.

After the wallet is created, give it a name you will recognise if you ever manage several wallets. The name helps you pick the right file during a restore, but the name itself does not protect anything; the recovery phrase does.

## Walk through the first-run screens

The software generates a recovery phrase, a list of words in a fixed order. Write the words down on paper, one after another, and check each spelling against the screen. Copy the order exactly: a single wrong word opens an empty wallet instead of yours.

The wallet then asks you to confirm several words from the list. This step catches reading errors while the phrase is fresh in front of you. Store the paper in a private place, never in an email, a cloud note or a screenshot.

## Write down what you will need later

Write the phrase on paper, and keep a second copy in a separate safe place. Do not type it into any website, chat or support message; genuine staff never ask for it. If you also save a backup file, note which wallet and date produced it, as explained in the <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-backup.md">Qtum Wallet backup guide</a>.

The address format is a separate choice from the recovery phrase. Qtum Wallet supports SegWit with p2sh-segwit (legacy) addresses and native bech32 addresses, and both types can send and receive QTUM. For a new wallet, the default address type is fine unless a service you use asks for a specific format.

## Protect the wallet with a passphrase

Once the wallet is open, set an encryption passphrase. The passphrase locks the wallet file on your computer, so someone who copies the file still cannot spend your coins. It is not the same thing as the recovery phrase and it cannot replace it. The <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-encrypt.md">guide to encrypting Qtum Wallet</a> covers the menu steps and what the passphrase means for staking.

## Practice a restore before you need it

A quick habit: restore the phrase into a test wallet later and confirm the addresses match. The <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-restore-seed-phrase.md">Qtum seed phrase restore steps</a> show the exact flow, and practising it while your coins are small makes a real recovery calm.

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

- [Back up your Qtum Wallet](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-backup.md)
- [Encrypt your Qtum Wallet with a passphrase](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-encrypt.md)
- [Restore an old Qtum wallet from a seed phrase](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-restore-seed-phrase.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
