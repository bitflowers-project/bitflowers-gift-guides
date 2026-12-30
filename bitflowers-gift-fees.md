![bitFlowers gift fees guide](assets/bitflowers-wallet-guide-article-banner.png)

# How Much Does a BitFlowers Gift Cost to Send?

What sets the cost of a gift, why small gifts lose the most, and who pays the fee.

## Downloads - v2.0.1

<p align="center"><a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitFlowers-wallet-v2.0.1-windows.exe`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitFlowers-wallet-v2.0.1-macos.dmg`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitFlowers-wallet-v2.0.1-LinuxGui.zip`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip) |


Send the gift from the current <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release</a> so the fee shows on the confirmation screen.

The short answer: a bitFlowers gift costs the network fee of the coin you send, and the screen shows that fee before you confirm. The amount you set is the amount the recipient claims. A fixed fee takes the largest share from a small gift, so check the total before you choose the size.

<!-- ARTICLE-BODY-BEGIN -->

## What makes up the cost of a gift

Two numbers matter: the gift amount and the network fee. The amount goes to the recipient through the gift link. The fee pays the network that confirms the transfer. The wallet shows both numbers together on the confirmation screen. The exact file for your platform sits on the <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release page</a>.

## Why small gifts feel expensive

A network fee costs roughly the same on a large transfer and on a small one. A fee of a few dollars takes a tiny share of a large gift and a huge share of a small one. That is why a ten dollar gift can arrive with a fee that hurts, while a hundred dollar gift carries the same fee with less effect. Pick a coin and a network with a low fee for small amounts.

## Who pays the network fee

The sender pays the network fee of the send. The recipient claims the gift amount with no purchase and no fee to open the link. The fee sits on the send screen, not on the claim page. When you let the recipient know what to expect, point them to the plain steps in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-claim-gift.md">how to claim a bitFlowers gift</a>.

## Compare gift fees with swap fees

A swap inside the wallet carries its own fee and rate, separate from a gift send. When you hold one coin and want to gift the other, read both numbers before you act. The swap side is explained in <a href="https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-fees.md">bitFlowers swap fees and rates</a>.

## Check the total before you confirm

Read the coin, amount, network and fee on the confirmation screen once more. When the fee looks large against the amount, raise the gift size or switch to the lower-fee network. The step order is in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-send-crypto-gift.md">send a bitFlowers crypto gift</a>.

## Compare with a gift card route

A gift card route hides the margin inside the card value and the discount. The side-by-side table of both routes sits in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-card-vs-wallet.md">crypto gift card vs bitFlowers wallet gift</a>.

## FAQ

### Does the recipient pay a fee to claim the gift?

No. The sender pays the network fee, and the recipient claims the full gift amount.

### Why does the fee change from day to day?

Network traffic sets the fee at the moment of the send. The wallet shows the current fee on the confirmation screen before you commit.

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

[Send a bitFlowers crypto gift](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-send-crypto-gift.md)
[bitFlowers swap fees and rates](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-fees.md)
[Crypto gift card vs bitFlowers wallet gift](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-card-vs-wallet.md)
[Check before you confirm a crypto send](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-confirm-before-send.md)
