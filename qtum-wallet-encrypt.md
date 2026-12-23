![Qtum Wallet encryption guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# How to Encrypt Your Qtum Wallet with a Passphrase

Lock the wallet file on your computer with a passphrase you can remember.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


Use a verified current build before changing wallet settings: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the official Qtum Wallet release</a> and install it.

Encryption protects the wallet file on your disk. With a passphrase set, copying the file no longer gives someone your coins, and the wallet asks for the passphrase before it can send or stake. The passphrase does not replace the recovery phrase and the recovery phrase does not replace the passphrase.

<!-- ARTICLE-BODY-BEGIN -->

## What wallet encryption protects

The passphrase encrypts the keys stored in the wallet file. Someone who copies the file from your computer or a backup drive gets an encrypted blob, not spendable keys. The protection covers the file, not your computer: malware that runs while the wallet is unlocked can still act, so keep the system clean and the passphrase private.

Choose a long passphrase that you do not use anywhere else. A sentence of several unrelated words is easier to remember than a short jumble and harder to guess. Store a reminder, never the passphrase itself, where someone else cannot read it.

Encryption options change between major versions, so run the <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">current Qtum Wallet release</a> before you change wallet settings.

## Set the passphrase in Qtum Wallet

Open the wallet and find the encrypt wallet option in the Settings menu. Enter the passphrase twice and confirm. The wallet re-encrypts the keys and restarts into a locked state.

After encryption the wallet stays locked until you enter the passphrase. Take the opportunity to export a fresh backup, because from now on the copy on disk is protected. The <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-backup.md">Qtum Wallet backup guide</a> describes both the file and the recovery phrase you need to keep.

## What changes after encryption

With a passphrase set, the wallet asks for it before it signs a send. Some operations need the wallet unlocked for a longer time. For staking, the wallet must be unlocked and online, so plan when you unlock and lock it again when you are done. The <a href="https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-wallet-unlock-for-staking.md">steps to unlock Qtum Wallet for staking</a> explain the difference between unlocking for staking and staying unlocked for sends.

If you forget the passphrase, the recovery phrase still restores the wallet in a fresh install. The passphrase cannot be recovered from the file by the project, and no service can unlock a wallet for you.

## Recover the wallet when the passphrase is lost

Install the current release, choose the restore option, and enter the recovery phrase words in order. The <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-restore-seed-phrase.md">seed phrase restore guide</a> covers the order of steps and the pruned node caveat. Set a new passphrase on the restored wallet and back it up again.

Never send a wallet file or a recovery phrase to anyone who offers to unlock it. Treat such offers as scams.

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
- [Unlock Qtum Wallet for staking](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-wallet-unlock-for-staking.md)
- [Restore an old Qtum wallet from a seed phrase](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-restore-seed-phrase.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
