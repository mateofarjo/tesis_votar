# Vot.Ar Blockchain

Electronic voting system with **verifiable anonymous voting**: voter identity is checked with biometrics, but the vote is recorded on an Ethereum smart contract with nothing that links it to the person. Thesis project for a Bachelor's degree in Information Systems (Argentina).

🔗 **Demo:** [votar-blockchain.vercel.app](https://votar-blockchain.vercel.app) · 🇪🇸 [Versión en español](README.md)

## The problem

A digital voting system has to solve two conflicting goals: knowing **who** votes (so each person votes only once) and not knowing **what** each person voted. Vot.Ar splits them:

1. **Identity:** voters register with their national ID and biometric verification (KYC + liveness). Only SHA-256 hashes are stored, never the raw ID.
2. **Vote:** the system issues a token signed with an **RSA blind signature**, so the authority signs it without seeing its content. The contract verifies the signature on-chain and marks the token as used, which prevents double voting without knowing whose token it is.

## How it works

```
Voter ──► /registro ──► Veriff or Didit (ID + biometrics) ──► webhook ──► PostgreSQL (hashes only)
   │
   ├──► /api/generar-token ──► single-use token, RSA blind signature
   │
   └──► /votar ──► /api/voto ──► VotacionContract (Sepolia)
                                   ├─ verifies the RSA signature (modexp precompile)
                                   ├─ rejects reused tokens
                                   └─ counts the vote and emits VotoEmitido

Election authority ──► /admin ──► opens and closes the ballot box on-chain
Anyone ──► /resultados ──► results read from the contract
```

## Features

- Registration with identity verification and liveness check, with two interchangeable providers (**Veriff** or **Didit**) behind a common adapter.
- Single-use vote tokens with configurable expiry and 2048-bit RSA blind signatures.
- `VotacionContract` in Solidity: ballot box with states (closed, open, finished), double-vote protection and signature verification without exposing identity.
- Election authority panel to open and close the ballot box.
- Live results read from the blockchain.
- Audit log, per-IP rate limiting and role-based sessions (voter and authority).

## Tech stack

| Layer | Technologies |
|---|---|
| Frontend & API | Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS |
| Auth | NextAuth.js |
| Database | PostgreSQL, Prisma |
| Blockchain | Solidity 0.8.20, Hardhat, OpenZeppelin, ethers.js v6, Sepolia testnet |
| Identity | Veriff / Didit (KYC and liveness) |
| Cryptography | RSA blind signatures (`blind-signatures`), SHA-256 |
| Tests | Hardhat (contract), Jest (blind signatures) |

## Run locally

Requirements: Node.js 18+, npm and Docker.

**Quick option (Windows, no external accounts):** the script starts PostgreSQL with Docker, generates RSA keys, writes `.env.local`, runs migrations, starts a Hardhat node and deploys the contract.

```bash
npm install
npm run setup:local
npm run dev
```

**Manual option:**

```bash
npm install
cp .env.example .env.local      # fill in the values
docker compose up -d            # PostgreSQL
npm run generate:keys           # RSA keys for blind signatures
npx prisma migrate deploy
npx hardhat node                # in another terminal
npm run deploy:local
npm run dev
```

The app runs at http://localhost:3000. Locally, the identity provider response can be simulated with `POST /api/test/trigger-veriff`.

### Tests

```bash
npm run test:contracts   # smart contract
npm run test:unit        # blind signatures
```

## Authors

Mateo Farjo and [JuliErre](https://github.com/JuliErre).
