![bitFlowers scam check guide](assets/bitflowers-wallet-guide-article-banner.png)

# How to Tell a Real BitFlowers Gift from a Scam

Spot fake gift messages, fake links and requests for recovery words before you act.

## Downloads - v2.0.1

<p align="center"><a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitFlowers-wallet-v2.0.1-windows.exe`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitFlowers-wallet-v2.0.1-macos.dmg`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitFlowers-wallet-v2.0.1-LinuxGui.zip`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip) |


Check every link against the official <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release</a> and the bitflowers-project account.

The short answer: a real bitFlowers gift comes from a sender you know as a gift link, and the claim page creates a new wallet for the recipient. The project never asks for recovery words, private keys or a fee to release a gift. Any message that demands these things, or arrives from a stranger with a prize, is a scam.

<!-- ARTICLE-BODY-BEGIN -->

## How a real bitFlowers gift arrives

A real gift arrives as a link from the sender you know, often with a personal message the sender wrote when creating it. The claim page shows the gift amount and asks you to create a wallet with fresh recovery words. That normal flow is described in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-without-wallet.md">gift bitcoin to someone without a wallet</a>.

## What bitFlowers never asks for

The project never asks for your recovery words, your private key or a payment to release a gift or a token. No genuine claim page asks you to type the recovery words of a wallet you already own. When a message asks for them, close it. When you already shared them, move your funds to a fresh wallet at once, as explained in <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-recovery-words-lost.md">lost bitFlowers recovery words</a>.

## Common scam patterns around gifts

Three patterns cover most cases. A stranger sends a free gift link that turns out to be a fake page. A message offers a prize or an airdrop for a small fee. A support account in a chat offers personal help and asks for your words. In each case the goal is the same: your keys or your money.

## Check the official name and download

The official project lives on the bitflowers-project GitHub account under the bitFlowers repository. The only official app files sit on the <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release page</a>.

Compare any download link with the official one in <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-download.md">bitFlowers wallet download page</a> before you open a file, and remember that no support person asks for keys.

## Know where the funds sit while unclaimed

A sender keeps a gift record, and the recipient claims it from the link. Nobody in the middle needs your keys. The custody model is explained in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-who-holds-gift.md">who holds a bitFlowers gift</a>.

## Report a fake gift

Report the fake message in the app or the chat where you received it, then open an issue on the official repository with a screenshot that shows no keys. The help route sits in the support guides. Never reply to the scammer with personal details.

## FAQ

### Is this message from bitFlowers real?

Check the sender against the person who promised you the gift, and check the link against the official release page. A stranger with a prize is a scam.

### Will bitFlowers ask for a fee to release a gift?

No. A fee request to release a gift or a token is a scam.

### I typed my recovery words into a page. What now?

Create a fresh wallet at once and move all funds into it. Treat the old wallet as public.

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

[Gift bitcoin to someone without a wallet](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-without-wallet.md)
[Lost bitFlowers recovery words](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-recovery-words-lost.md)
[bitFlowers wallet download](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-download.md)
[Who holds a bitFlowers gift](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-who-holds-gift.md)
