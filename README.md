
# UNI DCA Trader (PWA)

A minimal Next.js PWA that connects to your wallet (WalletConnect), previews quotes, and executes a **laddered DCA** strategy for UNI using Uniswap v3 (via Universal Router).

> NOTE: Swap calls are stubbed for safety in this starter. You will need to finish the Universal Router calldata build before broadcasting real swaps.

## Quick start
```bash
cd frontend/pwa-next
npm install
npm run dev
```
Open http://localhost:3000

## Configure
- Replace `projectId` in `app/page.tsx` with your **WalletConnect** project ID.
- Add a proper RPC (Infura/Alchemy) by configuring `http('https://...')` in the wagmi `createConfig` if desired.

## Strategy controls
- Base order USD: size of each DCA buy
- Step drop %: percentage price decline before placing the next ladder order
- Max steps: maximum number of DCA orders
- Max exposure USD: cap on total buys
- Take-profit %: target gain (from average cost) to trigger sells (not implemented in starter)

## Production tasks
- Implement true quotes via Uniswap QuoterV2 or SOR
- Implement Permit2 approvals & Universal Router swap calldata
- Add sell logic (take-profit) and P/L tracking
- Add persistence and risk controls (daily loss caps, cooldowns)
