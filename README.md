# Cookchain Solo Miner

Mine COOK on Cookchain Mainnet using your CPU. Choose **one** download for your device. This repository distributes the miners and installation instructions.

| Device | Download | Requirements |
| --- | --- | --- |
| **Android smartphone** | **[Download the Android app (.apk)](https://github.com/cookarmyofficial-alt/cookchain-miner/releases/download/v1.4.0/CookRandomX-1.4.apk)** | v1.4 · Android 10 or later · ARM64 or x86-64 |
| Windows PC | [Download the installer (.exe)](https://github.com/cookarmyofficial-alt/cookchain-miner/releases/download/v1.4.0/Cookchain-Solo-Miner-Setup-x64-1.4.0.exe) | v1.4.0 · Windows x64 |
| Linux PC or server | [Download the Docker build package (.tar.gz)](https://github.com/cookarmyofficial-alt/cookchain-miner/releases/download/v1.4.0/cookchain-solo-v1.4.0.tar.gz) | v1.4.0 · Linux x86-64 with Docker |

[Android checksums](https://github.com/cookarmyofficial-alt/cookchain-miner/releases/download/v1.4.0/SHA256SUMS.txt) · [Desktop checksums](https://github.com/cookarmyofficial-alt/cookchain-miner/releases/download/v1.4.0/SHA256SUMS.txt) · [All releases](https://github.com/cookarmyofficial-alt/cookchain-miner/releases)

Verify the downloaded file against its checksum before installation. GitHub's automatic source archives contain the repository files. Use the downloads above to get the miners.

## Solo pool

Default URL: [https://cookscan.net/miningpool](https://cookscan.net/miningpool). The pool distributes round data and forwards signed proofs. The contract pays the winner directly. No pool fee. Gas sponsorship depends on relay capacity. In direct mode, desktop clients send signed anonymous speed reports to Cookscan. Set COOK_REPORT_RATE=0 on Linux to disable direct reports. Each pool session reports an anonymous worker ID and hashrate. Submitted payout addresses and transaction hashes are public. Use only a trusted Cookchain-compatible HTTPS pool.

Android: edit **Solo pool URL** before starting. Windows: press Enter for sponsored mode, then accept the default or enter another URL. Linux: change `COOK_POOL_URL` below.

## Worker statistics

On the pool page, enter your payout address or click a wallet in the results. The short worker ID identifies a running session and changes on restart. Each pool miner reports its platform, anonymous session ID, speed and local target hit count. Its public payout address becomes associated with the session upon submission. A local hit is not a payout: the clients send nonce and score reports in batches, with a signed proof for the best hit per batch. The pool checks competitive candidates and submits improvements during the final eight blocks. Received reports are unverified. Network delays, invalid work and sponsorship limits can prevent inclusion. Mining continues during uploads. Monitor battery, heat and CPU use. Temporary overload triggers limited retries within the current round.

## Android smartphones

The APK installs **Cook RandomX** directly on an Android phone. It mines on the phone itself, with no PC required. It does not run on iPhones.

1. Download the APK on your phone. Open it from Downloads and follow Android's installation prompts. If upgrading, install over the existing app to preserve local statistics.
2. Enter your **public COOK payout address** and double-check it. Never enter a seed phrase or private key.
3. Choose a CPU thread limit and optionally enable **Mine only while charging**. Allow notifications and tap **Start mining**.
4. You can lock the screen. Stop mining from the notification or inside the app. Android may restrict background activity.

The app uses sponsored submissions while the relay is available. The dashboard shows block height, confirmed blocks found, COOK mined and accepted shares. Bronze, Silver and Gold counters track verified payouts for this device and address.

Mining can generate substantial heat and drain the battery. Start with a low thread limit and monitor your phone.

## Windows

Run the installer and open Cookchain Solo Miner. Enter your public COOK payout address in the dashboard and select Start mining. Close the window to stop. Console.cmd retains the optional SELF mode for self-funded direct mining.

## Linux

Extract the archive into an empty directory. Replace the payout placeholder with your public COOK address. Protect the volume containing your local signing material.

```sh
docker build -t cookchain-solo .
docker volume create cook-mining-data
docker run --rm -v cook-mining-data:/mining-data -e COOK_POOL_URL=https://cookscan.net/miningpool -e BENEFICIARY=YOUR_PUBLIC_COOK_ADDRESS cookchain-solo
```

For direct self-funded mining set `COOK_POOL_URL=solo`. First run `docker run --rm -v cook-mining-data:/mining-data --entrypoint /usr/local/bin/node cookchain-solo gas-address.cjs` and fund that gas address. Finish any pending self-funded settlements in direct mode before switching.

## How rewards work

RandomX is a memory-intensive proof-of-work algorithm. The miner tries different nonces to find a low score. Each Cookchain mining round spans 32 blocks. An accepted share can still be beaten by a lower score before the round closes.

The winning submission receives a tier when the round settles.

| Tier | Draw probability for the winner | Reward multiplier | Initial reward |
| --- | ---: | ---: | ---: |
| Bronze | 89.5% | 1× | 0.5 COOK |
| Silver | 10% | 4× | 2 COOK |
| Gold | 0.5% | 10× | 5 COOK |

The base reward decreases at scheduled halvings. Mining does not guarantee a payout. [View Cookchain Explorer](https://cookscan.net/)
