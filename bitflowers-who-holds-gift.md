![bitFlowers gift custody guide](assets/bitflowers-wallet-guide-article-banner.png)

# Who Holds Your bitFlowers Gift Before It Is Claimed

Where the funds sit from send to claim, and why no company holds them.

## Downloads - v2.0.1

<p align="center"><a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitFlowers-wallet-v2.0.1-windows.exe`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitFlowers-wallet-v2.0.1-macos.dmg`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitFlowers-wallet-v2.0.1-LinuxGui.zip`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip) |


Install the current <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release</a> from the bitflowers-project account before your first gift.

The short answer: before the claim, the gift sits at a wallet address on the blockchain that the gift link unlocks. After the claim, the recipient wallet holds it with its own keys. bitFlowers is a self-custody wallet, so the project holds no funds and freezes no accounts. A confirmed send stays final, and an unclaimed gift returns to the sender after its expiry period.

<!-- ARTICLE-BODY-BEGIN -->

## Follow the gift from send to claim

The sender wallet creates the gift and locks the funds at an address on the blockchain. The link carries the claim for that address. When the recipient opens the link, creates a wallet and claims, the funds move into that wallet. The sender steps are in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-send-crypto-gift.md">send a bitFlowers crypto gift</a>.

The wallet that creates the gift comes from the <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release page</a>.

## Self-custody, not a custodial account

bitFlowers Wallet keeps the keys on your computer. There is no account to freeze and no platform hold to lift, because no company sits between you and the funds. The same rule applies to the recipient wallet after the claim. The safety review explains the trade-off at <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-review-safety.md">bitFlowers wallet safety review</a>.

## What happens when the project changes or stops

The wallet is open source and lives on the bitflowers-project GitHub account, so the software stays available to read and rebuild. Your recovery words restore the wallet on any computer, and the funds sit on the blockchain rather than on a project server. The source repository is described in <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-github-repo.md">official bitFlowers GitHub repository</a>.

## Unclaimed gifts and the expiry return

A gift that nobody claims waits at its blockchain address until the expiry period ends, then returns to the sender wallet. The status screen shows unclaimed, claimed or expired at any time. What the sender can do during the wait is in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-never-claimed.md">recipient never claimed the gift</a>.

## A record you can check later

Every gift has a reference, a date and an amount. Keep that line with your paper backup so a family question or a tax question has an answer. The six facts to record are listed in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-records.md">keep records of bitFlowers gifts</a>.

## FAQ

### Are my funds on hold before the claim?

No company holds a hold on the gift. The funds wait for the recipient to claim them, then the recipient wallet controls them.

### Does bitFlowers own the gift after I send it?

No. The funds sit on the blockchain, and the recipient wallet controls them after the claim.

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
[Recipient never claimed the gift](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-never-claimed.md)
[bitFlowers wallet safety review](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-review-safety.md)
[bitFlowers GitHub repository](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-github-repo.md)
