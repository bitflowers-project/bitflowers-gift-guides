![bitFlowers wrong address guide](assets/bitflowers-wallet-guide-article-banner.png)

# Sent to the Wrong Address with bitFlowers: What Can Be Done

Why a confirmed blockchain send is final, and how to prevent the next mistake.

## Downloads - v2.0.1

<p align="center"><a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitFlowers-wallet-v2.0.1-windows.exe`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitFlowers-wallet-v2.0.1-macos.dmg`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitFlowers-wallet-v2.0.1-LinuxGui.zip`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip) |


Keep the wallet on the current <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release</a> so the confirmation screen and its checks are active.

The short answer: a blockchain send is final. When a gift or a send went to a wrong address, the bitFlowers wallet cannot pull it back. Ask the receiving platform for help when the address belongs to a service you know, and treat anyone who promises guaranteed recovery as a scam. Then run the checks below before your next send.

<!-- ARTICLE-BODY-BEGIN -->

## Why a confirmed send cannot be reversed

A transfer writes to the blockchain and every node keeps that record. No wallet, including bitFlowers, holds a button that reverses it. That design protects the recipient from a sender who wants the funds back after the fact. What self-custody means for ownership sits in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-who-holds-gift.md">who holds a bitFlowers gift</a>.

## What you can try straight away

When the address belongs to an exchange or another platform, open a ticket with that platform and give the transaction details. Some platforms help recover funds sent to their own deposit addresses. When the address is unknown, no service can reach it. The official help route of this project is listed in <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-help-support.md">bitFlowers wallet help and support</a>.

## Check the address you used

Copy the address from the transaction details and compare every character with the address you meant to use. Check the network as well, because the same coin on another network reaches a different address. If the transfer went to a custody service, ask whether it credits that network.

## Prevent the next wrong send

Three habits stop most mistakes. Send a small test amount to a new address first, read the confirmation screen aloud and use the check list in <a href="https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-confirm-before-send.md">check before you confirm a crypto send</a>. Do the same before a gift to a new recipient.

Install the newest app from the <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release page</a> so the confirmation screen is current.

## When the mistake was a gift link

A gift link goes to whoever opens it, so a link sent to the wrong person works for that person. Check the status of the gift and let the unclaimed gift expire back to your wallet, as explained in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-cancel.md">cancel or undo a bitFlowers gift</a>.

## FAQ

### Can bitFlowers support reverse the transaction?

No. A confirmed blockchain transfer is final, and the project holds no key to your wallet.

### Someone offered to recover my funds for a fee. Is that real?

No. A paid recovery promise after a wrong-address send is a scam. Nobody can reverse a confirmed transfer.

### I sent USDT on the wrong network. What now?

Contact the receiving platform with the transaction details. When the address is not a known service, the transfer stays where it is.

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

[Check before you confirm a crypto send](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-confirm-before-send.md)
[Cancel or undo a bitFlowers gift](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-cancel.md)
[Who holds a bitFlowers gift](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-who-holds-gift.md)
[bitFlowers wallet help and support](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-help-support.md)
