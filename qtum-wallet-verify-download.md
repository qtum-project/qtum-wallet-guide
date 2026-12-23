![Qtum Wallet download verification guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# How to Verify a Qtum Wallet Download with SHA-256

Compare the published SHA-256 value with your file before you open it.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


Every official installer has a fixed value, and the current build is listed on the <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">Qtum Wallet release page</a> together with its SHA-256 checksum.

A SHA-256 checksum is a fingerprint of a file. If one byte of the installer changes, the fingerprint changes completely. Matching the fingerprint on your computer against the value published for release v30.4 proves that your copy is the exact file the project published and that the transfer finished correctly.

<!-- ARTICLE-BODY-BEGIN -->

## Why the SHA-256 value matters

A familiar filename and the right logo do not prove that a file is genuine. A modified installer can keep both. The checksum is the part an attacker cannot fake without producing a different file. When the two values match, you know the installer is the published build.

Run the command on the file you downloaded, not on a shortcut or on a renamed copy. If the value differs, do not open the installer. Delete the file and download it again from the release page. The page that lists every value is the same one used in the <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-download.md">Qtum Wallet download guide</a>.

## Check the file on Windows

Open Command Prompt in the folder that holds the installer, for example your Downloads folder. Run `certutil -hashfile Qtum-core-wallet-v30.4-win-setup.exe SHA256` and compare the printed value with the Windows line on the release page.

The expected Windows value for v30.4 is b091d53fc58ca068aa64ef01049272c0032e9c5d1d38c78614a16843d50fc1b6. Spaces in the printed result do not matter. Any other character in the string means the file is not the published installer.

## Check the file on macOS

Open Terminal and run `shasum -a 256 Qtum-core-wallet-v30.4-macos.dmg` in the folder that holds the download. The expected macOS value for v30.4 is 4c3fca43b54e53c2c54d6da160bffa74b25db37e1e75a5e93e83a697f9cb0fc5.

When the value matches, continue with the <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-install.md">installation steps for macOS</a>. Do not skip the check because the download looked quick.

## Check the file on Linux

Open a terminal in the download folder and run `sha256sum Qtum-core-wallet-v30.4-linux.zip`. The expected Linux value for v30.4 is c829fc912f44b5fcbed773c273f776046687086ce42dc06c65ec481f9e41636e.

After the value matches, extract the archive and confirm that it contains the program before you run anything. A mismatch means the file is corrupt or was replaced in transit; remove it and start again from the release page.

## When the value does not match

Stop and do not install the file. Check that you downloaded the right platform file and that the download completed. If the browser shows a finished download and the value still differs, treat the file as unsafe and remove it, then <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the installer again from the release page</a> and repeat the check.

<a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-fake-download.md">Recognising a fake Qtum wallet download</a> explains how lookalike pages and modified files reach users, and what to do if you already opened one.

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

- [Qtum Wallet download for Windows macOS and Linux](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-download.md)
- [How to install Qtum Wallet](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-install.md)
- [How to spot a fake Qtum wallet download](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-fake-download.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
