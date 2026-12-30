![bitFlowers cancel gift guide](assets/bitflowers-wallet-guide-article-banner.png)

# Can You Cancel or Undo a bitFlowers Crypto Gift?

What can be undone, what cannot, and how an unclaimed gift returns to you.

## Downloads - v2.0.1

<p align="center"><a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitFlowers-wallet-v2.0.1-windows.exe`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitFlowers-wallet-v2.0.1-macos.dmg`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitFlowers-wallet-v2.0.1-LinuxGui.zip`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip) |


Use the current <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release</a> so the gift status screen shows the claim state and the expiry date.

The short answer: you cannot cancel a confirmed transfer. An unclaimed gift returns to your wallet when its expiry period ends, so check the status first and ask the recipient to claim promptly. Once the recipient claims the gift, the funds are theirs and stay theirs.

<!-- ARTICLE-BODY-BEGIN -->

## Check whether the gift was claimed

Open the gift in your wallet and read its status: unclaimed, claimed or expired. The status decides every option below. When the recipient reports an error on the claim page, the fix list is in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-not-claiming-fix.md">bitFlowers gift not claiming fix</a>.

## Why a confirmed send is final

A confirmed blockchain transfer is written into the chain and no wallet can pull it back. That protects the recipient. The wallet holds the keys on the sender computer before the claim and the recipient holds the keys after it, as explained in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-who-holds-gift.md">who holds a bitFlowers gift</a>.

## When the unclaimed gift returns

An unclaimed gift waits for the recipient until its expiry period ends. The status screen shows the expiry date, and at that point the gift returns to the sender wallet. The wallet does not offer an early cancel of an unclaimed gift. What you can do during the wait is listed in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-never-claimed.md">recipient never claimed the gift</a>.

## Avoid the need to cancel

Send a small test gift first when you try the flow with a new recipient, and read the confirmation screen before you press confirm. The full check list sits in <a href="https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-confirm-before-send.md">check before you confirm a crypto send</a>.

The newest file for your platform is on the <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release page</a>.

## FAQ

### Can I cancel a gift that is still unclaimed?

There is no early cancel. The gift returns to your wallet when its expiry period ends without a claim.

### Can I change the amount after I send?

No. A confirmed transfer is final. Send a new gift for a different amount.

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

[bitFlowers gift not claiming fix](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-not-claiming-fix.md)
[Who holds a bitFlowers gift](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-who-holds-gift.md)
[Recipient never claimed the gift](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-never-claimed.md)
[Check before you confirm a crypto send](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-confirm-before-send.md)
