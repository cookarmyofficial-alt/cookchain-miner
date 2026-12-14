# Cookchain Solo Miner

Mine COOK on Cookchain Mainnet using your CPU. Choose **one** download for your device. This repository distributes the miners and installation instructions.

| Device | Download | Requirements |
| --- | --- | --- |
| **Android smartphone** | **[Download the Android app (.apk)](https://github.com/cookarmyofficial-alt/cookchain-miner/releases/download/v1.1.3/CookRandomX-1.1.apk)** | v1.1 · Android 10 or later · ARM64 or x86-64 |
| Windows PC | [Download the installer (.exe)](https://github.com/cookarmyofficial-alt/cookchain-miner/releases/download/v1.1.3/Cookchain-Solo-Miner-Setup-x64-1.1.3.exe) | v1.1.3 · Windows x64 |
| Linux PC or server | [Download the Docker build package (.tar.gz)](https://github.com/cookarmyofficial-alt/cookchain-miner/releases/download/v1.1.3/cookchain-solo-v1.1.3.tar.gz) | v1.1.3 · Linux x86-64 with Docker |

[SHA-256 checksums](https://github.com/cookarmyofficial-alt/cookchain-miner/releases/download/v1.1.3/SHA256SUMS.txt) · [All releases](https://github.com/cookarmyofficial-alt/cookchain-miner/releases)

Verify the downloaded file against its checksum before installation. GitHub's automatic source archives contain the repository files. Use the downloads above to get the miners.

## Android smartphones

The APK installs **Cook RandomX** directly on an Android phone. It mines on the phone itself, with no PC required. It does not run on iPhones.

1. Download the APK on your phone. Open it from Downloads and follow Android's installation prompts. If upgrading, install over the existing app to preserve local statistics.
2. Enter your **public COOK payout address** and double-check it. Never enter a seed phrase or private key.
3. Choose a CPU thread limit and optionally enable **Mine only while charging**. Allow notifications and tap **Start mining**.
4. You can lock the screen. Stop mining from the notification or inside the app. Android may restrict background activity.

The app uses sponsored submissions while the relay is available. The dashboard shows block height, confirmed blocks found, COOK mined and accepted shares. Bronze, Silver and Gold counters track verified payouts for this device and address.

Mining can generate substantial heat and drain the battery. Start with a low thread limit and monitor your phone.

## Windows

Run the installer and open Cookchain Solo Miner. Press Enter for sponsored mining or type `SELF` to pay your own network fees. Follow the prompts and verify your public COOK payout address before starting.

## Linux

Extract the archive into an empty directory. From that directory, build the image and create a persistent volume for the gas signer.

```sh
docker build -t cookchain-solo .
docker volume create cook-mining-data
docker run --rm -v cook-mining-data:/mining-data --entrypoint /usr/local/bin/node cookchain-solo gas-address.cjs
```

The last command prints the public gas address. This version pays transaction fees from that address. Protect the volume because it contains the signing key. Ensure the signer has COOK for gas. Replace the placeholder below with your public payout address before running.

```sh
docker run --rm -v cook-mining-data:/mining-data \
  -e COOK_CHAIN_ID=20261001 -e RPC=https://rpc.cookscan.net/evm \
  -e CONTRACT=0x34a8b10391cfe37b90be37755b9fa2a4dec184d9 \
  -e BENEFICIARY=YOUR_PUBLIC_COOK_ADDRESS cookchain-solo
```

## How rewards work

RandomX is a memory-intensive proof-of-work algorithm. The miner tries different nonces to find a low score. Each Cookchain mining round spans 32 blocks. An accepted share can still be beaten by a lower score before the round closes.

The winning submission receives a tier when the round settles.

| Tier | Draw probability for the winner | Reward multiplier | Initial reward |
| --- | ---: | ---: | ---: |
| Bronze | 89.5% | 1× | 0.5 COOK |
| Silver | 10% | 4× | 2 COOK |
| Gold | 0.5% | 10× | 5 COOK |

The base reward decreases at scheduled halvings. Mining does not guarantee a payout. [View Cookchain Explorer](https://cookscan.net/)
