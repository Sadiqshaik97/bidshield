# 🛡️ BidShield

> A privacy-first decentralized application built on the Midnight Network.

![Midnight](https://img.shields.io/badge/Midnight-Network-blue)
![Compact](https://img.shields.io/badge/Compact-Smart%20Contracts-success)
![React](https://img.shields.io/badge/React-Frontend-61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue)
![License](https://img.shields.io/badge/License-MIT-green)

---

# 📖 Overview

BidShield is a privacy-first decentralized application developed on the **Midnight Network**.

This repository is my **Level 1 submission** for the **RiseIn x Midnight Builder Program**.

The project demonstrates:

- Midnight development environment setup
- Compact smart contract compilation
- Smart contract build
- Proof Server configuration
- Frontend build
- Wallet connection
- Successful blockchain transaction

Future versions of BidShield will evolve into a **privacy-preserving sealed-bid auction platform** powered by Midnight's zero-knowledge capabilities.

---

# 💡 Initial Product Idea

BidShield is a decentralized private auction platform where users can participate in sealed-bid auctions without revealing their bid amounts publicly.

Unlike traditional blockchain auctions where every bid is visible on-chain, BidShield leverages Midnight's privacy-first architecture and Compact smart contracts to keep bids confidential until the auction is finalized.

Level 1 focuses on establishing the complete Midnight development workflow and successfully interacting with the blockchain.

---

# ✨ Level 1 Features

- ✅ Midnight Full DApp template
- ✅ Compact smart contract compilation
- ✅ Smart contract build
- ✅ Proof Server setup
- ✅ React frontend
- ✅ Wallet connection (1AM Wallet)
- ✅ Transaction execution
- ✅ GitHub repository
- ✅ Project documentation

---

# 🛠️ Technology Stack

| Technology | Purpose |
|------------|---------|
| Midnight Network | Privacy-first blockchain |
| Compact | Smart Contract Language |
| React | Frontend |
| TypeScript | Application Logic |
| Node.js | Runtime |
| Docker | Proof Server |
| Git | Version Control |
| GitHub | Repository Hosting |

---

# 📂 Project Structure

```text
bidshield/

├── api/
├── bboard-cli/
├── bboard-ui/
├── contract/
├── screenshots/
├── README.md
├── package.json
└── .gitignore
```

---

# ⚙️ Prerequisites

Install the following before running the project:

- Node.js v24+
- Docker Desktop
- Compact Compiler
- Rust
- Git
- 1AM Wallet

---

# 🚀 Setup Instructions

Clone the repository

```bash
git clone https://github.com/Sadiqshaik97/bidshield.git

cd bidshield
```

Install dependencies

```bash
npm install

cd api
npm install

cd ../contract
npm install

cd ..
```

---

# 🔨 Compile Smart Contract

```bash
cd contract

npm run compact
```

Build the contract

```bash
npm run build
```

---

# 🐳 Start Proof Server

```bash
docker run -d \
-p 6300:6300 \
-e PORT=6300 \
midnightnetwork/proof-server:latest
```

Verify

```bash
docker ps
```

---

# 🌐 Build and Run Frontend

```bash
cd bboard-ui

npm install

npm run build:start
```

Open

```
http://127.0.0.1:8080
```

---

# 👛 Wallet Integration

This project uses **1AM Wallet**.

Steps:

1. Install the 1AM Wallet browser extension.
2. Create or import a wallet.
3. Fund the wallet using the Midnight faucet.
4. Connect the wallet to the application.
5. Approve the transaction.
6. Wait for transaction confirmation.

---

# 🔒 Public State vs Private Witness

## Public State

Information that can be publicly visible:

- Contract address
- Transaction hash
- Auction ID (future versions)
- Auction status

## Private Witness

Sensitive information that remains private:

- Bid amount
- Bidder secret
- Zero-knowledge witness
- Proof inputs

Midnight allows applications to keep confidential data private while still proving correctness on-chain.

---

# 📜 Smart Contract

**Deployed Compact Contract Address:**
`843ef1842ecc4f67f6d4a1a5371f94a610e529ae8d3e9e211fa6b6e1c21506ef`

---

# 📸 Screenshots

The repository includes screenshots of:

- ✅ Project creation
- ✅ Compact compilation
- ✅ Contract build
- ✅ Proof Server running
- ✅ Frontend running
- ✅ Wallet connected
- ✅ Transaction confirmation
- ✅ Contract deployment (if applicable)

---

# 🚀 Future Roadmap

## Level 2

- Custom BidShield UI
- Wallet-first landing page
- Responsive dashboard

## Level 3

- Create Auction
- Submit Private Bid
- Auction List

## Level 4

- Sealed-bid Compact smart contract
- Zero-knowledge bid verification
- Reveal phase

## Level 5

- Production-ready privacy auction platform
- Advanced dashboard
- Analytics
- Deployment to Midnight

---

# 🧪 Level 1 Demonstration

This submission successfully demonstrates:

- Environment setup
- Compact smart contract compilation
- Smart contract build
- Proof Server configuration
- Frontend build
- Wallet connection
- Successful transaction execution

---

# 👨‍💻 Author

**Sadiq**

B.Tech Information Technology

RiseIn x Midnight Builder Program

GitHub: https://github.com/Sadiqshaik97

---

# 📄 License

This project is licensed under the MIT License.
