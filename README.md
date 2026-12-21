# Trustline

Trustline explores how a buyer might trace a shipment back to its origin. The repository contains a [React dashboard](frontend/src/pages/Dashboard.tsx), [wallet utilities](frontend/src/lib/wallet.ts) and Soroban [token](contracts/src/modules/token.rs) and [oracle](contracts/src/modules/oracle.rs) modules.

**Project status** · Batch registration, custody transfers and recalls are design goals. The dashboard includes placeholder controls. No verified deployment or complete on-chain batch history is documented.

## Run the frontend

Use Node.js 22 and npm. In `frontend/`, copy [.env.example](frontend/.env.example) to `.env` and supply testnet settings for any configured contracts. Install Freighter for wallet checks.

```sh
cd frontend
npm install
npm run dev
```

Open the URL printed by Vite. Inspect the dashboard first with the wallet disconnected, then connect a testnet wallet. Check that the account display changes. A wallet connection alone does not verify a contract transaction.

## Build and test

Run `npm run build` from `frontend/` for the TypeScript and Vite build. With Rust and Cargo installed, run `cargo check` and `cargo test` from `contracts/`. Check the number of tests discovered before drawing any coverage conclusions.

The repository includes generated scaffolding. Marella Venkata Deepak maintains this copy. See the [contract composition](contracts/src/lib.rs) for the implemented modules.
