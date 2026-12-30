![bitFlowers send crypto gift guide](assets/bitflowers-wallet-guide-article-banner.png)

# How to Send a BitFlowers Crypto Gift

Choose a coin and amount, add a message, confirm the send and share the gift link.

## Downloads - v2.0.1

<p align="center"><a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitFlowers-wallet-v2.0.1-windows.exe`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitFlowers-wallet-v2.0.1-macos.dmg`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitFlowers-wallet-v2.0.1-LinuxGui.zip`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip) |


Send the gift from the current <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release</a> installed on your computer.

The short answer: open bitFlowers Wallet, choose the gift option, pick Bitcoin or USDT, type the amount, add an optional message, choose the network and confirm. The wallet creates a gift link. Send that link to the recipient, who opens it, sets up a wallet and claims the gift.

<!-- ARTICLE-BODY-BEGIN -->

## Start with the official wallet and a balance

Gifts are sent from bitFlowers Wallet on your desktop. Install the newest file for Windows, macOS or Linux, open the wallet and check that your balance covers the gift and the network fee. The download guide is in <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-download.md">bitFlowers wallet download page</a>.

Download the official file for your computer from the <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release page</a>.

## Choose the coin, amount and network

Pick Bitcoin or USDT, then type the amount you want the recipient to receive. Choose the network for the send; for USDT the network decision matters most, and the choices are explained in <a href="https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-usdt-network.md">which USDT network to use</a>. The screen shows the fee before you confirm.

## Add a message the recipient will read

A gift can carry a personal message. Write a short line with your name and a hint about what the gift is, because the text travels with the link. Keep recovery words and passwords out of the message, and write only what you would print on a card.

## Confirm the gift and share the link

Read the confirmation screen once more: coin, amount, network and fee. When the values are right, confirm. Copy the gift link and send it to the recipient through the channel you normally use.

Walk the recipient through the claim steps in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-claim-gift.md">claim a bitFlowers gift</a>.

## Check the cost before you choose the size

A small gift can lose a large share to the network fee. The full breakdown of the cost sits in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-fees.md">how much a bitFlowers gift costs to send</a>.

Run the final check list in <a href="https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-confirm-before-send.md">check before you confirm a crypto send</a> before you press confirm.

## How long the gift takes to arrive

The gift link is ready as soon as the send is confirmed. The recipient can open it at once, and the claimed balance appears after the network confirms the transfer. Standard confirmation times depend on the network you picked.

## FAQ

### Can I send a gift to someone who has never used crypto?

Yes. The recipient opens the link, creates a wallet from the claim page and claims the gift without prior experience.

### Can I change the amount after I confirm?

No. A confirmed transfer is final, so set the right amount before you press confirm.

### Do I need the recipient wallet address?

No. The gift link carries the claim, so the recipient opens it and claims without sending you an address.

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

[Claim a bitFlowers gift](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-claim-gift.md)
[How much a bitFlowers gift costs](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-fees.md)
[Check before you confirm a crypto send](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-confirm-before-send.md)
[Which USDT network to use](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-usdt-network.md)
