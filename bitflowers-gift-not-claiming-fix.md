![bitFlowers gift claim error guide](assets/bitflowers-wallet-guide-article-banner.png)

# bitFlowers Gift Will Not Claim: Fix Every Error Step by Step

Fix a gift link that fails at the open, the wallet setup or the claim step.

## Downloads - v2.0.1

<p align="center"><a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitFlowers-wallet-v2.0.1-windows.exe`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitFlowers-wallet-v2.0.1-macos.dmg`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitFlowers-wallet-v2.0.1-LinuxGui.zip`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip) |


Reinstall or update the current <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release</a> before you test the claim again.

The short answer: work through three checks in order. Install the current release, open the gift link from the newest sender message, and finish the wallet setup with the recovery words written on paper. An error at the claim step means one of these three is incomplete or the link has reached its expiry.

<!-- ARTICLE-BODY-BEGIN -->

## Reinstall the current release first

Close the app, download the file for your system and install it over the old version. An older build can fail the claim page or the sync after the claim. The files and checksums sit on the official release page. The install steps are repeated in <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-download.md">bitFlowers wallet download page</a>.

Download the official file for your system from the <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release page</a>.

## Check the gift status and the link

Open the gift in the sender wallet or in the recipient claim page and read the status: unclaimed, claimed or expired. Use the link from the newest message the sender sent. When the status reads expired, the gift returned to the sender and a new gift is needed, as explained in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-never-claimed.md">recipient never claimed the gift</a>.

## Finish the wallet setup before you claim

The claim step fails when the recovery words were not written down or the setup was closed halfway. Restart the claim page, finish the setup and write the words on paper. The recipient walk-through is in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-claim-gift.md">how to claim a bitFlowers gift</a>.

## Error by error fixes

| What you see | Likely cause | Fix |
| --- | --- | --- |
| The link opens but the page stays blank | Browser cache or a blocked script | Reload the page, try another browser, open the link on another device |
| The claim button does nothing | Wallet setup not finished | Complete the backup step and confirm the written words |
| The page says the gift is expired | The expiry period ended | Ask the sender for a new gift |
| The page says the gift is already claimed | A second claim attempt | Check the balance in the wallet that claimed it first |
| The balance stays at zero after the claim | Network is still confirming | Wait for the transfer to confirm, then check again |
| The desktop app will not connect | Outdated release or a firewall block | Reinstall the current release and allow the app through the firewall |

## Contact support with the gift reference

When the table does not solve it, open an issue on the official repository and add the gift reference, the wallet version and the exact error text. The help route sits in <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-help-support.md">bitFlowers wallet help and support</a>. Never add recovery words to a ticket or a chat.

## FAQ

### The page says the gift is already claimed. What now?

A gift claims once. Check the wallet that claimed it and its balance, and ask the sender to compare the gift status.

### Can I claim the same gift twice?

No. Each gift link claims once, and a second attempt shows the already-claimed status.

### Does the sender lose the gift when it expires?

No. After the expiry period the unclaimed gift returns to the sender wallet.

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

[Recipient never claimed the gift](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-never-claimed.md)
[How to claim a bitFlowers gift](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-claim-gift.md)
[bitFlowers wallet download](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-download.md)
[bitFlowers wallet help and support](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-help-support.md)
