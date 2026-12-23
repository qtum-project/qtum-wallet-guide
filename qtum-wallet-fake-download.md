![Qtum Wallet fake download guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# How to Spot a Fake Qtum Wallet Download

Check the address, the file and the checksum before you trust any installer.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


A real download comes from the project release page; <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">open the Qtum Wallet release page</a> to see the official files for v30.4.

Scammers copy the Qtum name, logos and wording to take people's funds. They buy search ads, post links in videos, send files in direct messages and build lookalike download pages. The page can look identical to the real one; only the address and the file checksum differ. Check both before you run any installer.

<!-- ARTICLE-BODY-BEGIN -->

## How fake wallet downloads reach users

Scammers copy the Qtum name, logo and wording. They buy search ads, post links in videos, send direct messages with a file attached and build lookalike download pages. The page can look identical to the real one; only the address and the file checksum differ.

A real download comes from the project release page; <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">open the Qtum Wallet release page</a> to see the official files.

## Check the file and the address

Type the address yourself or use a bookmark you made from an official page. Check the version and filename against the release page, and compare the SHA-256 value after the download. The <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-verify-download.md">steps to verify a Qtum Wallet download</a> show the commands.

If Windows or macOS shows a security warning for a file you did not expect, stop. Do not disable your security software to run an installer.

## What to do if you installed a fake

Close the program, disconnect the computer from the internet if the app asks for phrases, and create a new wallet from a verified installer on a clean computer. Move any remaining funds to the new wallet. Report the incident through the project's public channels so other users see the warning.

Scam offers that target old tokens follow the same pattern; <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-legacy-erc20.md">Legacy ERC-20 QTUM tokens explained</a> lists the specific traps.

## Official properties only

Official Qtum properties include the Qtum website qtum.org, the documentation at docs.qtum.info, the block explorer qtum.info and the project GitHub account that publishes this wallet and its releases. A wallet that is not listed there is not from the project. Never share your recovery phrase, private key or wallet password with anyone who contacts you, even if they claim to be support.

The basic product facts about the wallet and the network are in <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-what-is.md">What Qtum Wallet is and what it does</a>.

## FAQ

### Which Qtum wallets are official?

The desktop wallet from the project release page, the web wallet at the official web wallet address and the light wallet Qtum Electrum are the wallets named by the project. Confirm every address against the official properties page.

### Where do I report a fake Qtum wallet?

Report it through the project's public community channels and security page. Do not send funds or files to anyone who promises to recover a loss.

### What are the official Qtum websites?

The official properties are qtum.org for the chain and blog, docs.qtum.info for documentation, qtum.info for the block explorer, and the project GitHub account for source code and releases. Type the address yourself rather than following a link from a message.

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

- [Verify a Qtum Wallet download with SHA-256](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-verify-download.md)
- [Legacy ERC-20 QTUM tokens explained](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-legacy-erc20.md)
- [What Qtum Wallet is and what it does](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-what-is.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
