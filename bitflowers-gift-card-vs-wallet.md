![bitFlowers gift card comparison guide](assets/bitflowers-wallet-guide-article-banner.png)

# Crypto Gift Card vs BitFlowers Wallet Gift: Feature Table

Compare a store gift card, a voucher site and a bitFlowers wallet gift on the same page.

## Downloads - v2.0.1

<p align="center"><a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitFlowers-wallet-v2.0.1-windows.exe`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitFlowers-wallet-v2.0.1-macos.dmg`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitFlowers-wallet-v2.0.1-LinuxGui.zip`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip) |


Evaluate the wallet route with the current <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release</a> from the official repository.

The short answer: a crypto gift card is bought from a third party and redeemed as a code. A bitFlowers wallet gift is sent from your desktop wallet as a link that the recipient claims. This table compares the routes on who holds the funds, what the recipient needs, fees, expiry and regional limits.

<!-- ARTICLE-BODY-BEGIN -->

## What each gifting route is

A store gift card is a code that a third-party issuer backs. A voucher site sells codes for coins or for goods. A bitFlowers wallet gift is a direct send from your own wallet, claimed through a link that creates the recipient wallet. The send flow is described in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-send-crypto-gift.md">send a bitFlowers crypto gift</a>.

## Feature table for the three routes

| Feature | Crypto gift card | Voucher site | bitFlowers wallet gift |
| --- | --- | --- | --- |
| Who holds the value before claim | Third-party issuer | Third-party seller or issuer | The recipient wallet address on the blockchain |
| Recipient needs first | Account on the issuer platform | Account or wallet that the site accepts | Nothing: a browser and the link |
| Claim method | Code entry | Code entry and coin selection | Gift link, then claim |
| Identity check for the recipient | Platform rules apply | Platform rules apply | None |
| Invalid or reused code | Common reported failure | Common reported failure | Single claim link, no code to reuse |
| Fee on a small amount | Set by the seller or issuer | Set by the site | Network fee, shown before confirm |
| Unclaimed value | Issuer rules apply | Issuer rules apply | Returns to the sender after expiry |
| Regional limits | Set by the issuer | Set by the site | Claim anywhere the wallet runs |

The comparison is a later build of the wallet, so confirm the table against the <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release page</a> notes when a new version appears.

## What the recipient needs first

The gift card and voucher routes want an account before the value moves. A bitFlowers recipient opens the link and creates a wallet on the spot. The recipient walk-through sits in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-without-wallet.md">gift bitcoin to someone without a wallet</a>.

## Fees on small gifts

A fixed fee hits a small gift hard. On the card routes the seller sets the margin and the code value often carries a discount. On a wallet gift the network fee is shown before you confirm, and the breakdown is in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-fees.md">how much a bitFlowers gift costs to send</a>.

## Regional limits to check

Issuer rules can block a code in another country. A wallet gift travels with the blockchain, so the recipient country matters only for local rules on crypto. Read the country notes in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-country.md">claim the gift in their country</a>.

## Code problems that do not apply to a link

Cards fail when a code was already redeemed, arrived incomplete or does not match the order. A bitFlowers gift uses one claim link tied to one gift, so the failure modes are a claim error or an expired link, and both have fixes in the help guides.

## FAQ

### Is a gift card better for a complete beginner?

A gift card suits a recipient who already has an account on that platform. A bitFlowers gift suits a beginner, because the claim page creates the wallet in one flow.

### Why does a voucher code fail to redeem?

Codes fail when they were reused, sold twice or not matched to the payment. That failure belongs to the third-party seller, not to the wallet.

### Can the recipient turn a bitFlowers gift into cash?

The recipient can send the claimed funds to any wallet address. Where the funds can be sold depends on the services available in their country.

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
[Gift bitcoin to someone without a wallet](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-without-wallet.md)
[How much a bitFlowers gift costs](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-fees.md)
[Can your recipient claim the gift in their country](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-country.md)
