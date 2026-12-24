# 🔐 ProofPass — Blockchain-Based Certificate Verification

**Verify Certificates. Trust Every Achievement.**

ProofPass is a blockchain-powered certificate verification platform designed to prevent certificate forgery and enable transparent authenticity checks.

## 🚀 Live Demo

https://thirunagarivarsha-bit.github.io/ProofPass/

## 🌟 Problem Statement

Traditional certificates can be forged, modified or misused. Manual verification can be time-consuming and difficult for institutions and employers.

## 💡 Our Solution

ProofPass uses Ethereum blockchain technology and SHA-256 cryptographic hashing to register, verify and revoke certificates.

Instead of storing complete certificates on the blockchain, ProofPass stores only their cryptographic hashes.

## ✨ Key Features

- **Certificate Issuance:** Authorized issuer registers a certificate hash.
- **Certificate Verification:** Upload a PDF to check its blockchain record.
- **Certificate Revocation:** Authorized issuer can revoke a registered certificate.
- **Tamper Detection:** Modified documents produce different hashes.
- **Blockchain Transparency:** Verification uses an Ethereum smart contract.
- **Privacy-conscious design:** Certificate PDF contents are not stored on-chain.

## 🛠️ Technology Stack

- HTML5
- CSS3
- JavaScript
- Ethers.js
- Solidity
- Ethereum Sepolia Testnet
- MetaMask
- GitHub Pages

## ⚙️ How It Works

1. Issuer selects a certificate PDF.
2. The application generates its SHA-256 hash.
3. The hash is registered on the Ethereum Sepolia blockchain.
4. A verifier uploads the certificate.
5. The application calculates its hash and checks the blockchain.
6. The system reports whether the certificate is valid, missing or revoked.

## 🔗 Blockchain Deployment

**Network:** Ethereum Sepolia Testnet

**Contract Address:**
`0x7e8f57b5b1cfed25845e230f2903c8a7180b803c`

**Etherscan:**
https://sepolia.etherscan.io/address/0x7e8f57b5b1cfed25845e230f2903c8a7180b803c

## 🔒 Security and Access Control

- Only the contract owner can issue certificates.
- Only the contract owner can revoke certificates.
- SHA-256 is used to generate document fingerprints.
- Certificate contents and personal information are not written to the blockchain.

## ⚠️ Current Limitations

- Currently deployed on Sepolia, an Ethereum test network.
- The current smart contract supports one authorized owner/issuer.
- Verification requires the exact original PDF file.
- This prototype is intended for demonstration and testing, not yet production deployment.

## 👩‍💻 Project Team

**HackHERS**

Built for the Elan & nVision 2027 Blockchain Hackathon at IIT Hyderabad.

## 🎯 Vision

To make certificate verification more transparent, reliable and accessible through blockchain technology.
