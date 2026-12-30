![bitFlowers gift for children guide](assets/bitflowers-wallet-guide-article-banner.png)

# How to Send a BitFlowers Gift to a Child

Set up a long-term gift for a child and keep an eye on it until they grow up.

## Downloads - v2.0.1

<p align="center"><a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitFlowers-wallet-v2.0.1-windows.exe`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitFlowers-wallet-v2.0.1-macos.dmg`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitFlowers-wallet-v2.0.1-LinuxGui.zip`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip) |


Send the family gift from the current <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release</a> installed on your computer.

The short answer: send a bitFlowers gift from your wallet and hold the wallet for the child until they are old enough. The current release gives parents a watch-only view of the balance. Keep the recovery words on paper in a safe place and record the gift so the value is clear later.

<!-- ARTICLE-BODY-BEGIN -->

## Plan the gift for a child

A long-term gift needs three decisions: who holds the wallet, where the paper backup lives and when the child takes over. Most families keep the wallet on a parent computer, store the paper words in a safe and hand over both on a birthday or a milestone. A gift in Bitcoin or USDT holds its own value over time without a paper certificate that can fade.

Install the newest app from the <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release page</a> before you set up the family wallet.

## Send the gift from your wallet

Choose Bitcoin or USDT, set the amount and add a message with the child name and the occasion. Confirm the gift from the wallet. The steps match the normal flow described in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-send-crypto-gift.md">send a bitFlowers crypto gift</a>.

## Keep the keys for the child until they grow up

Create the wallet in your own name on your computer and write the recovery words on paper. Store a second copy in another safe place, because the child cannot restore the wallet without those words. The full backup habit sits in <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-first-setup.md">bitFlowers wallet first setup</a>.

## Watch the balance without moving funds

The current release includes a watch-only view, so a parent sees the balance without spending from the wallet. The child sees the same balance when you open the app together. The meaning of self-custody for the child is explained in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-who-holds-gift.md">who holds a bitFlowers gift</a>.

## Hand over the wallet at the right time

When the child is ready, sit together and walk through the claim steps in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-claim-gift.md">how to claim a bitFlowers gift</a>. From that day the child controls the funds and keeps the paper words.

## Keep a record of the gift

Note the date, the amount and the purpose. A simple record helps the family and answers a tax question later, as described in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-records.md">keep records of bitFlowers gifts</a>.

## FAQ

### Can a child own a bitFlowers wallet?

A parent or guardian holds the wallet and the recovery words while the child is young. The child takes control when you hand over both.

### Can the gift be split between two children?

Yes. Send one gift per child and keep a separate wallet and record for each.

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
[Who holds a bitFlowers gift](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-who-holds-gift.md)
[Keep records of bitFlowers gifts](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-records.md)
[How to claim a bitFlowers gift](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-claim-gift.md)
