# DeFi Launchpad DApp - Token Sale Dashboard (Ethereum)

Next.js + Solidity project for running an ERC20 token presale dashboard with wallet connection, on-chain purchase flow, admin controls, and deploy scripts for Ethereum testnet.

## Overview

This repository includes:

- A frontend dApp (Next.js) with wallet integration
- A Hardhat smart contract workspace under `web3/`
- An ERC20 token contract (`LINKTUM`) and presale contract (`TokenICO`)
- Deployment script for Holesky

## Tech Stack

- Next.js 13
- React 18
- Tailwind CSS
- Wagmi + RainbowKit + Ethers.js
- Solidity `0.8.19`
- Hardhat
- OpenZeppelin ERC20

## Repository Structure

```text
DeFi-Launchpad-DApp-Token-Sale-Dashboard-on-Ethereum/
  pages/
  components/
  context/
  provider/
  public/
  web3/
    contracts/
      LINKTUM.sol
      TokenICO.sol
    scripts/
      deploy.js
    hardhat.config.js
  package.json
  README.md
```

## Smart Contracts

### `LINKTUM.sol`

- ERC20 token using OpenZeppelin
- Symbol: `LTUM`
- Minted supply on deploy: `10,000,000,000 * 10^decimals`

### `TokenICO.sol`

Main features:

- Configurable token price (`updateTokenPrice`)
- Sale token assignment (`setSaleToken`)
- Buy flow (`buyToken`) with ETH payment
- Owner token withdrawal (`withdrawAllTokens`)
- Rescue for non-sale tokens (`rescueTokens`)
- Read-only contract summary (`getContractInfo`)
- Direct ETH transfer blocked via `receive()`

## Frontend Status

The app wiring is present (wallet provider, contract context, environment-driven config), but several dashboard feature components are still scaffold placeholders. Example placeholder modules currently return simple stub content:

- Token sale / transfer / admin / withdraw / transaction sections
- Parts of dashboard and user/admin overview

The Home/Header/theme wiring and Web3 context logic are implemented, while major dashboard views still need feature completion.

## Prerequisites

- Node.js 18+
- npm
- MetaMask wallet
- WalletConnect project ID (Reown)

For contract deployment:

- Holesky RPC URL
- Deployer private key with test ETH

## Frontend Setup

Install dependencies:

```bash
npm install
```

Run development server:

```bash
npm run dev
```

Open:

`http://localhost:3000`

## Smart Contract Setup (`web3/`)

```bash
cd web3
npm install
npm run compile
```

Deploy to Holesky:

```bash
npm run deploy-holesky
```

Deployment script prints addresses to copy into frontend env vars.

## Environment Variables

Create `.env.local` at project root for frontend:

```env
NEXT_PUBLIC_WALLET_CONNECT_PROJECT_ID=
NEXT_PUBLIC_RPC_URL=
NEXT_PUBLIC_TOKEN_ICO_ADDRESS=
NEXT_PUBLIC_LINKTUM_ADDRESS=
NEXT_PUBLIC_OWNER_ADDRESS=

NEXT_PUBLIC_TOKEN_NAME=
NEXT_PUBLIC_TOKEN_SYMBOL=
NEXT_PUBLIC_TOKEN_SUPPLY=
NEXT_PUBLIC_PER_TOKEN_USD_PRICE=
NEXT_PUBLIC_NEXT_PER_TOKEN_USD_PRICE=
NEXT_PUBLIC_CURRENCY=
NEXT_PUBLIC_BLOCKCHAIN=
NEXT_PUBLIC_DOMAIN_URL=
NEXT_PUBLIC_EXPLORER_TOKEN_URL=
NEXT_PUBLIC_EXPLORER_ADDRESS_URL=
NEXT_PUBLIC_TOKEN_LOGO=
NEXT_PUBLIC_TOKEN_DECIMAL=
```

Create `.env` inside `web3/` for Hardhat deployment:

```env
NETWORK_RPC_URL=
PRIVATE_KEY=
```

## Available Scripts (Frontend)

- `npm run dev` - Start Next.js dev server
- `npm run build` - Build and export app
- `npm run start` - Start production server
- `npm run lint` - Run lint checks

## Available Scripts (Contracts)

Inside `web3/`:

- `npm run compile` - Compile Solidity contracts
- `npm run deploy-holesky` - Deploy contracts to Holesky
- `npm run node` - Start local Hardhat node

## Known Issues / Cleanup Opportunities

- Several UI modules are placeholders and need full implementation.
- Some utility functions include bugs/incomplete return values and should be reviewed before production use.
- Frontend network config currently targets `holesky` in Wagmi config.

## Author

Suprit Raj

