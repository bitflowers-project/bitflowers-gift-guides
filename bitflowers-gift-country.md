![bitFlowers gift country guide](assets/bitflowers-wallet-guide-article-banner.png)

# Can Your Recipient Claim a bitFlowers Gift in Their Country?

What decides where a gift can be claimed, and what to check before you send.

## Downloads - v2.0.1

<p align="center"><a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitFlowers-wallet-v2.0.1-windows.exe`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitFlowers-wallet-v2.0.1-macos.dmg`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitFlowers-wallet-v2.0.1-LinuxGui.zip`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip) |


Eligibility shows on the current <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release</a> before you confirm a gift.

The short answer: a bitFlowers gift travels on the blockchain, so no issuer blocks it by country. The current release shows the supported countries and any claim restrictions before you confirm. Check two things before you send: the recipient can receive crypto where they live, and local tax rules apply to them.

<!-- ARTICLE-BODY-BEGIN -->

## Check the claim restrictions before you send

The send screen shows the supported countries and any claim restrictions for the gift. Read that panel before you confirm. When the recipient country is on the restricted list, the screen tells you before the funds move. The full send order is in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-send-crypto-gift.md">send a bitFlowers crypto gift</a>.

## What the recipient needs in their country

The recipient needs a browser and a device to open the gift link, then creates a wallet and claims the gift. No exchange account and no identity check sit in that flow. Local rules on holding crypto can still apply to the recipient, and a wallet does not change them.

## Local rules that are not built into the wallet

Tax rules, reporting rules and limits on crypto services differ by country. The wallet carries the gift, and the tax and legal questions stay with the reader and their adviser. The general guide sits in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-tax.md">is a crypto gift taxable</a>.

## Compare with issuer country limits

A gift card or a voucher carries the rules of its issuer, and those rules often block a code in another country. The table that compares the routes sits in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-card-vs-wallet.md">crypto gift card vs bitFlowers wallet gift</a>.

## Check the release before a cross-border gift

A new version can add a country or change a restriction. Read the notes on the <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release page</a> before a gift to a new country.

## FAQ

### Can my recipient claim a gift in another country?

Yes. The claim page opens in any country, and the send screen shows the supported countries before you confirm.

### What happens if the recipient cannot claim where they live?

The send screen shows the restriction first. When a gift stays unclaimed, it returns to your wallet after its expiry period.

### Does the recipient need a local exchange account?

No. The claim page creates a self-custody wallet for the recipient.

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
[Crypto gift card vs bitFlowers wallet gift](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-card-vs-wallet.md)
[Is a crypto gift taxable](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-tax.md)
[bitFlowers gift fees](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-fees.md)
