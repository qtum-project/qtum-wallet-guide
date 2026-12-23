![Qtum Wallet backup guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# How to Back Up Your Qtum Wallet

Save the wallet file and the recovery phrase so a lost computer never costs you coins.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


Run the current software when you make the backup: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and update first so the file format and your notes agree.

A Qtum wallet backup has two parts: the recovery phrase you wrote down when the wallet was created, and the wallet backup file the software can export. They protect you in different ways, and a careful owner keeps both, stored privately and tested before the day they are needed.

<!-- ARTICLE-BODY-BEGIN -->

## What a backup must contain

The recovery phrase is a list of words that restores the wallet in the current or a later version of the software. The wallet file is a copy of your wallet data from this computer. Keep at least the phrase, because it survives a dead disk and a new machine.

Write down the date and which wallet the file came from. Two wallets with similar names are easy to mix up later, and restoring from the wrong file opens an empty wallet rather than the one you expected.

## Save the wallet file in Qtum Wallet

Use the wallet backup option in the File menu and save the file to a folder you control, such as a USB drive kept offline. Repeat the export after important changes, for example after adding addresses or importing keys. Keep older copies instead of overwriting them.

If the wallet is encrypted, the backup file is protected by the same passphrase. Back up after you encrypt so the copy you keep is the protected one; the <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-encrypt.md">Qtum Wallet passphrase guide</a> explains what encryption covers.

Before you export, confirm the build you are running. The <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">Qtum Wallet v30.4 release</a> is the current version, and a backup from it restores cleanly in the same version later.

## Store both copies where they stay private

Keep the paper phrase and the wallet file offline, in separate places if possible. Do not store them in email, cloud note apps, chat threads or password managers that sync to the web. Do not photograph the phrase. Anyone who reads the phrase can spend the coins and no support team can reverse that.

A sealed envelope in a safe or a deposit box works well. If you split copies between two locations, make sure each place is private on its own.

## Test the backup before you need it

Restoring once while the wallet is healthy proves that your notes are complete and the words are legible. Install the current release on a spare computer or after renaming your wallet file, then follow the <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-restore-seed-phrase.md">seed phrase restore steps</a> and check that the addresses match your records.

Run the same check before a version update, so the fresh copy is known to work.

## Keep backups current after updates

A wallet update does not remove your coins, but it can change files on disk. The guide on <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-update.md">how to update Qtum Wallet safely</a> covers the order: back up, update, open, confirm balances, keep the old copy. Do not delete the old backup just because the update finished without errors.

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

- [Encrypt your Qtum Wallet with a passphrase](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-encrypt.md)
- [Restore an old Qtum wallet from a seed phrase](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-restore-seed-phrase.md)
- [Update Qtum Wallet and keep your backup](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-update.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
