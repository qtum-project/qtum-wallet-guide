![Qtum Wallet update guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# How to Update Qtum Wallet and Keep Your Backup

Back up, install the new release over the old one and confirm the wallet.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


The current build is v30.4: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it over the previous version.

Updating is safe when you keep a backup and install over the old app instead of deleting it. The wallet file stays in place, the passphrase does not change and your balances return as soon as the node catches up with the new blocks.

<!-- ARTICLE-BODY-BEGIN -->

## Back up before you update

Save a fresh backup of the wallet file and confirm that you still know the recovery phrase before you install anything new. Updating the application does not delete your coins, but a known-good backup turns any surprise into a small problem.

The backup steps are in the <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-backup.md">Qtum Wallet backup guide</a>, which covers both the wallet file and the recovery phrase.

## Install the new release over the old one

Close the wallet completely. Run the installer for your platform from the release page: Windows setup file, macOS DMG or Linux ZIP. On Windows the setup keeps your wallet data; on macOS drag the new app to Applications and replace the old one; on Linux extract the archive over the previous folder.

The current build is v30.4, so <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it over the old version.

Your passphrase does not change with an update. If the wallet is encrypted, the same passphrase opens it, as described in the <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-encrypt.md">Qtum Wallet passphrase guide</a>.

## Check the wallet after the update

Open the wallet and wait for the node to catch up with any blocks that arrived while it was closed. Check that the balance and the history match your records before you send anything.

If the sync does not move, use the <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-not-syncing.md">fixes for Qtum Wallet not syncing</a>. A short sync after an update is normal; a stuck height is not.

## When a network upgrade needs a newer version

Qtum releases sometimes include a protocol change or a minimum version for a network upgrade. Read the release notes on the release page before you decide to skip a version. Staying on the current release is the simplest way to be ready for a hard fork; older software can need the update before it works with the current chain.

A password or recovery phrase cannot be recovered by an update. Keep every backup and record of the wallet type, because an update does not recreate secrets you have lost.

## FAQ

### Can a wallet update recover a lost password or recovery phrase?

No. An update replaces the software, not your keys. If you lost the passphrase, restore the wallet from the recovery phrase; if you lost both, no update or service can bring them back.

### Should I delete the old backup after updating?

No. Keep the old backup and the old wallet file in a private place. They cost nothing and they remain a working fallback.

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
- [Qtum Wallet not syncing: fix a stuck sync](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-not-syncing.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
