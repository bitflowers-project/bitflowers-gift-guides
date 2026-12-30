![bitFlowers gift records guide](assets/bitflowers-wallet-guide-article-banner.png)

# How to Keep Records of Your BitFlowers Gifts

A simple record for each gift that answers tax and family questions later.

## Downloads - v2.0.1

<p align="center"><a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitFlowers-wallet-v2.0.1-windows.exe`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitFlowers-wallet-v2.0.1-macos.dmg`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitFlowers-wallet-v2.0.1-LinuxGui.zip`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip) |


Keep your wallet on the current <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release</a> so gift references stay easy to find.

The short answer: write down six facts for each gift, then keep the note with your paper backup. Record the date, the coin, the amount, the network, the gift reference and the recipient. The note proves the gift for a tax question and settles family questions about who received what.

<!-- ARTICLE-BODY-BEGIN -->

## The six facts to record for each gift

Write one line per gift in a notebook that stays with your important papers. Date of the send, coin and amount, network, gift reference, recipient name and the date of the claim when it arrives. Six facts take a minute and answer almost every later question.

| Fact | Where it comes from |
| --- | --- |
| Send date | Wallet transaction list |
| Coin and amount | Confirmation screen |
| Network | Confirmation screen |
| Gift reference | Gift status screen in the wallet |
| Recipient name | Your own note |
| Claim date | Gift status screen after the claim |

## Where to find the gift reference

Open the gift in your wallet and copy the reference shown on the gift status screen. The reference links a gift to its claim without exposing any key. Your wallet, updated from the current <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release page</a>, shows the status and the expiry date in the same place.

## Prove the gift for a tax question

A dated note with the amount and the transaction details answers the first question of any tax review. The general treatment of crypto gifts and the moment to call a professional are covered in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-tax.md">is a crypto gift taxable</a>.

## Store the record with your backup

Keep the record near the paper recovery words, but never write the words into the record itself. The backup layout is described in <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-first-setup.md">bitFlowers wallet first setup</a>.

## Record the claim date when the gift lands

Ask the recipient to confirm the day they claimed, then add that date to your line. The recipient side of the flow is in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-claim-gift.md">how to claim a bitFlowers gift</a>.

## Note an unclaimed gift too

When a gift expires and returns to your wallet, write that date on the same line. The status steps are in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-never-claimed.md">recipient never claimed the gift</a>.

## FAQ

### How long should I keep gift records?

Follow the record keeping period of your country. When you are not sure, keep the notes for several years after the gift.

### Do I need a signature from the recipient?

No. A gift link needs no signature. A note with the recipient name and the claim date covers the record.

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

[Is a crypto gift taxable](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-tax.md)
[How to claim a bitFlowers gift](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-claim-gift.md)
[Recipient never claimed the gift](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-never-claimed.md)
[bitFlowers wallet first setup](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-first-setup.md)
