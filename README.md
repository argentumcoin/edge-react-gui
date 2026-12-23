![Edge Wallet](assets/argentum-wallet-desktop-client-app-banner.png)

# Edge Wallet

Multi-currency mobile wallet application source, published on the argentumcoin account. The downloads below are the companion Argentum Wallet desktop app.

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


## What this repository does

This repository holds the Edge Wallet multi-currency mobile wallet application source. Edge Wallet is a mobile wallet application that handles many currencies in one app, and this tree is its application code: the screens, the wallet logic and the build setup for the mobile app.

Be clear about what this repository is not. It is an Edge wallet codebase, not the Argentum Wallet desktop client. Argentum Wallet is the official desktop client for the Argentum (ARG) proof-of-work chain, published in the [argentum-wallet](https://github.com/argentumcoin/argentum-wallet) repository, and the downloads at the top of this page are that companion desktop app. Nothing in the Edge tree installs Argentum Wallet, and nothing in the Argentum Wallet install package comes from this tree.

The license here is BSD-3-Clause, which is different from the MIT license of the Argentum Wallet client. The default branch is `allen/newBridge`. The application source is written for a mobile runtime and a JavaScript toolchain, so it builds into a mobile app rather than a Windows, macOS or Linux desktop package.

Both products can sit on the same account without sharing code. Edge Wallet is a multi-currency mobile wallet application, and the Argentum Wallet desktop client is a separate open-source program for one proof-of-work chain. A reader who arrives here from a search for an Argentum mobile wallet should go to the release page of the main repository instead, take the desktop package for their computer and keep the two codebases apart.

## Who uses it

Developers who read or extend Edge Wallet source use this repository. The main workflows are reading how the multi-currency wallet handles accounts and keys, working on the application screens, and building a test copy of the mobile app on a development machine.

People who want the Argentum desktop wallet should not start here. Use the download block on this page or the release page of the main repository, then follow the [install guide](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-install-guide.md) for Windows, macOS or Linux. If your question is whether Argentum Wallet runs on a phone, the answer is no: there is no Android or iOS app for Argentum Wallet and no light client, as the article [Argentum Wallet Mobile App: Android and iOS Availability](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-mobile-app.md) explains. Edge Wallet is a separate product and does not turn Argentum Wallet into a mobile app.

Wallet users who hold ARG in Argentum Wallet keep their keys in wallet.dat on the desktop, not in this tree. The [backup guides](https://github.com/argentumcoin/argentum-wallet-backup) cover that file, and the [safety rules](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-safety-rules.md) list the secrets no helper ever needs.

## Setup

Setup follows the usual route for a mobile application source tree. Install Git, clone the branch the repository uses, then follow the repository README for the toolchain versions and the install and run commands of that branch:

```bash
git clone -b allen/newBridge https://github.com/argentumcoin/edge-react-gui
```

The tree is a JavaScript mobile application, so a current Node.js release with its package manager is the first thing to install, together with the mobile development tools the repository README names. The README in the branch you checked out is the authority for exact versions, because they change between branches.

If your goal is a working Argentum wallet rather than mobile application source, skip this setup entirely. The Argentum Wallet desktop install takes a few steps on Windows, macOS or Linux, and the [download guide](https://github.com/argentumcoin/argentum-wallet-setup) for the client matches each desktop to the right package. The companion project [edge-currency-bitcoin](https://github.com/argentumcoin/edge-currency-bitcoin) holds the Bitcoin currency plugin that Edge wallet codebases use, and the [argentum](https://github.com/argentumcoin/argentum) repository holds the Argentum network integration tree.

## Contents

The repository contains the Edge Wallet application source on the branch `allen/newBridge`, the project README that the repository carries under the title Edge Wallet, and the BSD-3-Clause license file. The source is a mobile wallet codebase, and the wallet's currency support is organized around currency plugins, one of which is the separate [edge-currency-bitcoin](https://github.com/argentumcoin/edge-currency-bitcoin) repository.

The rest of the account holds the Argentum work: [argentum-wallet](https://github.com/argentumcoin/argentum-wallet) for the official desktop client and its release, [argentum-wallet-setup](https://github.com/argentumcoin/argentum-wallet-setup) for install guides, [argentum-wallet-sync](https://github.com/argentumcoin/argentum-wallet-sync) for peers and block height, and [argentum-wallet-backup](https://github.com/argentumcoin/argentum-wallet-backup) for wallet.dat backups.

## Documentation and license

Read the README in the branch you check out for the maintained build and run notes. For the Argentum desktop client, the account publishes guides that cover installation, sync and key safety, including [What Is Argentum Wallet? Desktop Client for the ARG Chain](https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-guide.md), the [download guide](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-download-guide.md) and the [backup guide](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-backup-guide.md).

This repository is released under the BSD-3-Clause license. Read the LICENSE file in the repository for the full terms. The Argentum Wallet desktop client in the main repository uses the MIT license instead, and its release packages carry published SHA-256 checksums on the release page.
