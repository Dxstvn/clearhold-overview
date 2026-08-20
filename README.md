# ClearHold

A blockchain-powered escrow platform for real estate and other high-value asset transactions.

**Source is private.** This repo documents the project for anyone who'd like an overview without access to the codebase.

## Status

Shelved before mainnet launch. Smart contracts were built, unit-tested, and deployed to testnet; the frontend was fully functional with some blockchain interactions still simulated rather than wired to the live contracts end to end.

## How it works

**Universal Escrow smart contract (Solidity, Hardhat).** Holds funds in ETH or any ERC20 token and takes a 2% service fee. Routes each payment intelligently depending on what the buyer and seller are using:
- **Direct transfer** — same token, same chain
- **Uniswap V2 swap** — different token, same chain
- **LayerZero / Stargate bridge** — cross-chain

Fund release is condition-gated on-chain: an authorized "condition updater" role (an oracle or backend service) has to mark a deal's condition as met before `releaseEscrow` can succeed, so the contract itself enforces that a transaction's terms were satisfied before money moves. Deployed and tested on Sepolia testnet, with cross-chain adapters configured for Polygon Amoy and Arbitrum Sepolia. Separate contract variants handle disputes and staking-based dispute resolution for contested transactions.

**On-chain reputation system.** A companion contract tracks a 0–100 reputation score per user. It's upgradeable (UUPS proxy pattern), access-controlled by role (updater / validator / slasher), pausable, and reentrancy-guarded, and it rate-limits how much a score can change per update and verifies reputation events via Merkle proofs, built specifically to resist Sybil attacks and collusion. Integrates Chainlink price feeds.

**App layer.** A two-stage transaction flow (initiation → completion) supports both seller-initiated and buyer-initiated deals, with full status tracking and multi-wallet support.

## Tech stack

- **Frontend:** Next.js (App Router), TypeScript, Tailwind CSS, shadcn/ui (Radix primitives), Zustand + React Context
- **Backend:** Custom API, Firebase Auth (JWT), Firestore (with real-time listeners), Google Cloud Storage for documents
- **Blockchain:** Solidity, Hardhat, Ethers.js, OpenZeppelin upgradeable contracts, Uniswap V2, LayerZero/Stargate, Chainlink

## Links

- [LinkedIn](https://linkedin.com/in/jasmindustin)
