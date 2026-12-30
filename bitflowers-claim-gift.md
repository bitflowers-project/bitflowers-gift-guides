![bitFlowers claim gift guide](assets/bitflowers-wallet-guide-article-banner.png)

# How to Claim a BitFlowers Gift: Step by Step

Open the gift link, set up a wallet, write your recovery words and claim the gift.

## Downloads - v2.0.1

<p align="center"><a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitFlowers-wallet-v2.0.1-windows.exe`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitFlowers-wallet-v2.0.1-macos.dmg`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitFlowers-wallet-v2.0.1-LinuxGui.zip`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip) |


The claim page and the desktop app come from the current <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release</a> of the bitflowers-project account.

The short answer: open the gift link the sender sent you. The claim page runs in your browser: create a wallet, write the recovery words on paper, then claim the gift. Your balance appears in your wallet, and from there you can send the funds to any wallet address.

<!-- ARTICLE-BODY-BEGIN -->

## Open the gift link on any device

Open the link on your phone or on a computer. The claim page loads in the browser and shows the gift amount and the sender message. Use the link from the newest message the sender sent you, and do not use links from other people who claim to offer a gift.

The claim page belongs to the official <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release</a>, so an up-to-date wallet and claim page show the same flow.

## Create your wallet and write down the recovery words

Choose the create option on the claim page. The page shows your new recovery words once; write them on paper in the exact order and store the paper offline. These words are the only key to the wallet you are about to open. The full backup habit is in <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-first-setup.md">bitFlowers wallet first setup</a>.

## Claim the gift and check your balance

Confirm the claim and wait for the page to finish. The gift moves into your new wallet and the balance shows the amount. When the claim shows an error, keep the page open and follow the fix list in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-not-claiming-fix.md">bitFlowers gift not claiming fix</a>.

## What you control after the claim

The funds are yours. The wallet is self-custody and your recovery words rebuild it on any computer. You can keep the balance, send to another wallet or ask the sender to explain how the transfer works, as described in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-send-crypto-gift.md">send a bitFlowers crypto gift</a>.

## Keep a record of the claimed gift

Write down the date, the amount and the gift reference. A record helps with your own tracking and with any tax question later, and the method is in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-records.md">keep records of bitFlowers gifts</a>.

## FAQ

### Do I need a crypto wallet before I claim?

No. The claim page creates one for you in a few minutes.

### Someone asks for my recovery words to release my gift. Is that real?

No. The claim page shows new words for you to write down. Nobody needs the words of an existing wallet to release a gift.

<!-- ARTICLE-BODY-END -->

## How to install bitFlowers

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe">bitFlowers-wallet-v2.0.1-windows.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `46253a5b34eadccc90b5fdca46001a4bb32e76c7fe6e86f3521af4f984902822`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg">bitFlowers-wallet-v2.0.1-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `2d1930306e6890a7e5a3cd70ff0c0f7e331d1a2673c32c308ecdf61b279c8962`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip && unzip -o app.zip && chmod +x bitFlowers-wallet && ./bitFlowers-wallet
```

Manual install:
1. Download <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip">bitFlowers-wallet-v2.0.1-LinuxGui.zip</a>.
2. Extract the archive.
3. Run `bitFlowers-wallet`.

Check the download: run the command below and compare the result with `e276a8aefbcdc19973424f2fd9d4e18de4a676efebaf72043f06a4779d736bc9`.

```bash
sha256sum app.zip
```


## Related guides

[bitFlowers wallet first setup](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-first-setup.md)
[bitFlowers gift not claiming fix](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-not-claiming-fix.md)
[Keep records of bitFlowers gifts](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-records.md)
[Send a bitFlowers crypto gift](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-send-crypto-gift.md)
