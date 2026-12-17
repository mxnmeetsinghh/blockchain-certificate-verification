# Blockchain-Based Secure Certificate Generation & Verification System

A decentralized web application (dApp) built on Ethereum smart contracts to issue, store, and verify digital credentials instantly—eliminating forgery and manual intermediary delays.

* **Author:** Manmeet Singh (MCA – Blockchain Technology, Amity University Online, Dec 2025)
* **Type:** Minor Project Proof-of-Concept (Hardhat Local Network)

## Key Features
* **Tamper-Proof Issuance:** Authorized issuers store unique certificate IDs and **SHA-256 cryptographic hashes** on-chain (rather than bulky PDFs), ensuring immutability and storage efficiency.
* **Instant Public Verification:** Employers and verifiers can validate any certificate in under a second using only the certificate ID—no intermediaries required.
* **Avalanche Effect Detection:** Even a single-byte modification to a certificate produces a completely different hash, enabling 100% fraud detection accuracy.

## Tech Stack
* **Smart Contract:** Solidity `0.8.x`, Hardhat
* **Frontend:** React.js, Tailwind CSS, `ethers.js v6`, MetaMask
* **Testing:** Mocha, Chai

## Measured Results
* **Verification Time:** **0.3 – 0.8 seconds** (down from 5–15 business days manually).
* **Test Suite:** **12/12 unit tests**, **8/8 integration tests**, and **15/15 scenario tests** passing.
* **Hash Verification Accuracy:** **100%**
* **Gas Usage:** ~85,000 gas (issuance), ~23,000 gas (verification).
* **Scalability:** Tested for 10+ concurrent verification requests without performance degradation.

## Future Enhancements
* Sepolia testnet deployment, batch certificate issuance, QR code verification, and IPFS document storage.
```[cite: 102, 104, 114, 115, 128, 129, 131]
