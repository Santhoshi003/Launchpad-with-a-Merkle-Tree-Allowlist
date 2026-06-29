# Merkle-Based NFT Launchpad (Full-Stack Web3)

## Why This Project Exists

NFT launches in production environments are rarely just “mint buttons.”
They involve access control, phase-based minting, off-chain coordination, and reproducible infrastructure.

This project explores those real-world constraints by implementing an NFT launchpad with:

- deterministic allowlist verification using Merkle Trees
- controlled public mint phases
- a containerized development setup that behaves consistently across machines

---

## System Architecture

The launchpad is composed of three coordinated layers:

### 1. On-chain layer

    - ERC721 NFT contract
    - Royalty enforcement via ERC2981
    - Allowlist verification using Merkle proofs
    -Public minting logic with supply controls

### 2. Off-chain utilities

    - Merkle tree generation from a static allowlist
    - Deployment and setup scripts
    - Environment configuration handling

### 3. Client layer

    - Next.js based minting interface
    - Wallet connection for UX parity with production DApps
    - Local RPC-based transaction execution for test reliability

---

## Technologies Used
- Solidity
- Hardhat
- OpenZeppelin
- Ethers.js
- Next.js
- Docker / Docker Compose
- MerkleTree.js

---

## Repository Layout
```
contracts/        → NFT contracts and interfaces
scripts/          → Merkle & deployment scripts
frontend/         → Minting DApp
allowlist.json    → Allowlisted addresses
Dockerfile        → Container definition
docker-compose.yml
.env.example
```

## Allowlist Design (Merkle Trees)

Instead of storing wallet addresses directly on-chain, the allowlist is compressed into a Merkle root.

This approach:
    - reduces gas costs
    - avoids on-chain storage bloat
    - mirrors industry-standard NFT launch practices

Merkle roots are generated off-chain from allowlist.json and injected into the contract during setup.

---

## Local Minting Model

For local evaluation, minting transactions are intentionally executed using Hardhat Account #0 via a JsonRpcProvider.

This decision:

    - eliminates dependency on MetaMask configuration
    - avoids network mismatch errors
    - guarantees predictable results during reviews and demos

The UI still exposes a wallet connect option to maintain realistic DApp behavior.

---

## Running the Stack

Prerequisite: Docker installed
```
docker-compose up --build
```

Once running:

- Frontend → http://localhost:3000
- Hardhat RPC → http://localhost:8545

---

## Merkle Root Generation
```
node scripts/generate-merkle.js
```

Reads from `allowlist.json` and outputs the computed Merkle root.

### Contract Compilation
```
npx hardhat compile
```

### Environment Configuration

All configurable values are documented in `.env.example`.

No production secrets are required for local execution.

---

## Verified Outcomes

- NFT minting functional in both allowlist and public modes
- Single and batch mints succeed
- Metadata reveal logic works as expected
- Frontend and blockchain services run consistently in Docker

---

## What This Demonstrates

- Practical use of Merkle Trees for access control
- Separation of on-chain and off-chain responsibilities
- Gas-conscious contract design
- Reproducible Web3 development environments
- End-to-end NFT launch mechanics

---

## Closing Thoughts

This project focuses less on “NFT hype” and more on engineering realism.

It reflects how modern NFT drops are actually built, tested, and shipped—making it suitable for technical evaluation, interviews, and portfolio review.