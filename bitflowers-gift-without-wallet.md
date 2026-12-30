![bitFlowers gift without a wallet guide](assets/bitflowers-wallet-guide-article-banner.png)

# How to Gift Bitcoin with bitFlowers to Someone Without a Wallet

Send a bitFlowers gift that a first-time recipient can open from a link.

## Downloads - v2.0.1

<p align="center"><a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitFlowers-wallet-v2.0.1-windows.exe`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitFlowers-wallet-v2.0.1-macos.dmg`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitFlowers-wallet-v2.0.1-LinuxGui.zip`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip) |


Start the gift flow from the current <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release</a> on your computer.

The short answer: send a bitFlowers gift from your desktop wallet. The recipient needs no wallet before you send it. They open the gift link, create a wallet in a few minutes, write the recovery words down and claim the gift. No exchange account and no identity check stand between the recipient and the gift.

<!-- ARTICLE-BODY-BEGIN -->

## Send the gift before the recipient has a wallet

The sender only needs bitFlowers Wallet with a funded balance. Choose Bitcoin or USDT, set the amount, add a message and confirm. The wallet creates a link you can send by any chat, email or message. The full flow is in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-send-crypto-gift.md">send a bitFlowers crypto gift</a>.

## What the recipient does when the link arrives

The recipient opens the link on a phone or a computer. The claim page creates a wallet, shows the recovery words once to write them on paper, then claims the gift. When the claim finishes, the balance sits in their own wallet. The step-by-step recipient guide is <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-claim-gift.md">how to claim a bitFlowers gift</a>.

## Why no account or identity check is needed

The claimed wallet is self-custody, so the recipient holds the keys and needs no exchange account. Personal details and identity checks belong to custodial platforms, not to opening a bitFlowers gift. The built-in swap shows its own limits before a swap, and those are described in <a href="https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-limits.md">bitFlowers swap limits and identity checks</a>.

## Common worries about a first crypto gift

Senders often ask two questions: what happens if the recipient forgets the words, and how to make the gift feel personal. Answer the first with a reminder to store the paper copy safely, and answer the second with a personal message on the gift. For a child recipient, the route is described in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-for-children.md">send a bitFlowers gift to a child</a>.

## Help the recipient finish safely

Tell the recipient three things: write the words on paper, never share them with anyone, and check the official <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release page</a> for the desktop app when they want the full wallet on a computer.

## FAQ

### Does the recipient need to install the desktop wallet?

No. The claim page runs in a browser. The desktop wallet adds the built-in swap and the full gifting features on Windows, macOS and Linux.

### What if the recipient waits before claiming?

The gift link stays available until its expiry period ends, and an unclaimed gift then returns to the sender.

### Is the gift a valid present for someone new to crypto?

Yes. The gift is the easiest first step, because the recipient claims a real wallet from a single link.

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
[How to claim a bitFlowers gift](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-claim-gift.md)
[bitFlowers gift for children](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-for-children.md)
[bitFlowers swap limits and identity checks](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-limits.md)
