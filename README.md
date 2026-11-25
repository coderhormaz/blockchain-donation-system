# Blockchain Donation System (DonationTracker)

Blockchain Donation System, shown as "DonationTracker" in the interface, is a web app for sending ETH donations on Base Mainnet from a browser wallet such as MetaMask. Each donation is a real on-chain transfer to one configured address, and the app keeps a donation list with BaseScan links in the user's own browser. It is a front-end project built with React, TypeScript, Vite and ethers.js.

**Live demo:** https://blockchain-donation-system-main.vercel.app

> The demo uses real ETH on Base Mainnet, not a testnet. Confirming a donation in your wallet sends real funds.

## Features

- Connect and disconnect MetaMask or another injected browser wallet
- Donate a preset or custom amount, up to 100 ETH per transaction, with a cause description of up to 200 characters
- Prompt to switch to Base Mainnet, or add it, when the wallet is on another network
- Donation list with amount, donor address, cause, date and a link to the transaction on BaseScan
- Totals for ETH donated, number of donations, unique donors and average donation, based on that list
- Messages for rejected transactions, low balance and network errors
- Light and dark themes

## How it works

1. The user connects a wallet and enters an amount and a cause.
2. The app checks that the wallet is on Base Mainnet (chain ID 8453).
3. The wallet sends a plain ETH transfer to the configured address, and the app waits for it to be confirmed.
4. The app saves the donation in the browser's `localStorage` and updates the list and totals.

| Data | Where it is kept |
| --- | --- |
| Amount, sender, recipient, transaction hash | On-chain, as a normal Base transaction |
| Cause description, list and totals | Only in the donor's browser |

There is no donation smart contract in this repository and the app does not call one.

## Tech stack

| Part | Used |
| --- | --- |
| Interface | React 18, TypeScript 5, Vite 5, React Router 6 |
| Styling | Tailwind CSS 3, shadcn/ui components |
| Blockchain access | ethers.js 6 |
| Network | Base Mainnet |

## Getting started

You need Node.js 18 or 20 and later, and a browser wallet.

```bash
git clone https://github.com/coderhormaz/blockchain-donation-system.git
cd blockchain-donation-system
npm install
```

Create a `.env.local` file in the project root:

| Variable | What it is for | Required |
| --- | --- | --- |
| `VITE_DONATION_ADDRESS` | Address that receives the donations | Set this to your own address. If it is missing, the project's default address is used |
| `VITE_BASE_CHAIN_ID` | Chain ID to use | No, defaults to `8453` |
| `VITE_BASE_RPC_URL` | RPC URL given to the wallet when it adds the network | No, defaults to `https://mainnet.base.org` |

```bash
npm run dev
```

The app opens at `http://localhost:8080`. Other scripts: `npm run build`, `npm run preview` and `npm run lint`.

## Project structure

```text
src/hooks/useDonations.ts             Network settings, ETH transfer and local donation list
src/components/WalletConnection.tsx   Wallet connection
src/components/DonationForm.tsx       Amount and cause form
src/components/DonationList.tsx       Donation list
src/pages/Index.tsx                   Main page and totals
src/components/ui/                    shadcn/ui components
```

## Limitations

- The donation list is not a shared public ledger. Each visitor sees only the donations made in their own browser, and clearing site data removes them.
- All donations go to the same address, whatever cause is typed. The cause is not recorded on-chain.
- There are no campaigns, goals, refunds or withdrawal rules.
- If the wallet is on another network, the page reloads after the switch and the donation has to be entered again.
- There are no automated tests.
- No licence file has been added yet.

## Possible improvements

- Add a donation contract that records the donor, amount and cause as an event
- Build the donation list and totals from on-chain data so that every visitor sees the same records
- Show the recipient address in the form before the user confirms
- Switch the network when the wallet connects, so that the form is not lost
- Add a testnet mode with the correct network name and explorer links
- Remove unused components such as `TestModeToggle.tsx`

## Author

Built by [Hormaz Daruwala](https://hormazdaruwala.com) ([@coderhormaz](https://github.com/coderhormaz)).
