# ASTRIDE

**Activity proof and community rewards for runners on Stellar.**

ASTRIDE is a mobile-first fitness app for recording real running activity, turning GPS or GPX data into verifiable activity history, and connecting that history to Stellar-based rewards, badges, and community challenges.

The project is built for hackathon iteration: the current app focuses on a polished runner experience, Supabase-backed activity storage, and a clear path toward Stellar/Soroban integrations for rewards and proofs.

## What ASTRIDE Does

- Tracks outdoor runs with live GPS stats and route visualization.
- Imports GPX files from running apps and computes route metrics.
- Stores activity, challenge, and profile data with Supabase.
- Lets runners join community challenges and compare progress.
- Prepares the wallet and contract configuration needed for Stellar testnet rewards.
- Ships as a responsive PWA-style Next.js app optimized for mobile use.

## Product Direction

ASTRIDE is not a speculative move-to-earn clone. The goal is to create a credible activity layer where runners can prove effort, join local crews, and earn recognition based on real participation.

The Stellar integration is intended to support:

- Testnet wallet connection and identity binding.
- Soroban contract calls for challenge entry, reward settlement, or badge minting.
- Public explorer links for transparent activity-related transactions.
- Optional USDC or custom asset rewards for challenge pools.

## Tech Stack

| Layer | Technology |
| --- | --- |
| App | Next.js 16, React 19, TypeScript |
| Styling | Tailwind CSS v4, custom UI components |
| Motion | Framer Motion |
| Data | Supabase PostgreSQL |
| Maps | Leaflet, React Leaflet |
| State | TanStack Query |
| Web3 path | Stellar Testnet, Soroban, Freighter-compatible flow |
| Deployment | Vercel |

## Getting Started

### Prerequisites

- Node.js 18.17 or newer
- npm 9 or newer
- A Supabase project
- Stellar testnet credentials when enabling wallet or contract features

### Install

```bash
npm install
```

### Configure Environment

Copy the example file and fill in the values for your local setup:

```bash
cp .env.example .env.local
```

Required for local data persistence:

```bash
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
```

Recommended for Stellar/Soroban development:

```bash
NEXT_PUBLIC_STELLAR_NETWORK=testnet
NEXT_PUBLIC_STELLAR_HORIZON_URL=https://horizon-testnet.stellar.org
NEXT_PUBLIC_SOROBAN_RPC_URL=https://soroban-testnet.stellar.org
NEXT_PUBLIC_STELLAR_EXPLORER_URL=https://stellar.expert/explorer/testnet
NEXT_PUBLIC_STELLAR_CONTRACT_ID=
NEXT_PUBLIC_STELLAR_REWARD_ASSET_CODE=
NEXT_PUBLIC_STELLAR_REWARD_ASSET_ISSUER=
```

Never commit `.env.local` or private keys.

### Database Setup

The SQL setup scripts live in `scripts/`.

```bash
# Review the schema first
open scripts/setup-db.sql
open scripts/setup-challenges.sql
```

Run the scripts in the Supabase SQL editor or through your preferred Supabase workflow.

### Run Locally

```bash
npm run dev
```

Open `http://localhost:3000`.

## Project Structure

```text
src/
  app/                 Next.js app routes
  components/          UI, layout, wallet, map, and product components
  hooks/               GPS, wallet, challenge, and persistence hooks
  lib/                 Supabase, chain config, utilities, GPX parsing
scripts/               Supabase SQL setup scripts
public/                PWA icons and public assets
docs/screenshots/      Product screenshots
```

## Current Status

Implemented:

- Landing page and mobile app shell
- Dashboard, run tracking, profile, leaderboard, community, and mint screens
- GPS tracking and GPX parsing
- Supabase client and database setup scripts
- PWA manifest and app icons

In progress:

- Stellar-native wallet flow
- Soroban contract integration
- Challenge reward settlement
- Badge minting and explorer-backed proof pages

## Development Notes

- Keep the app mobile-first and practical for runners.
- Keep activity data verifiable without adding speculative reward mechanics.
- Use Supabase for app data and Stellar/Soroban for public reward or proof events.
- Avoid committing secrets, generated build output, or local-only credentials.

## Scripts

```bash
npm run dev      # Start the local dev server
npm run build    # Build for production
npm run start    # Start the production server
npm run lint     # Run ESLint
```

## License

This repository is private unless a license is added.
