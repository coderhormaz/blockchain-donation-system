# Blockchain Donation System — DonationTracker

A frontend for a blockchain donation platform: browse campaigns, donate through a connected wallet, and see donation activity visualised in charts.

## Live Demo

https://blockchain-donation-system-main.vercel.app/

## Features

- Donation and campaign pages
- Wallet interaction via ethers.js
- Charts of donation data (recharts)
- Built with Lovable

## Tech Stack

- Vite, React, TypeScript
- ethers.js
- recharts
- Lovable-generated project scaffold

## Getting Started

Prerequisites: Node.js and npm, plus a wallet (e.g. MetaMask) for the donation flow.

```bash
npm install
npm run dev
```

Create a `.env` file based on `.env.example` and fill in your own values before running.

## Notes

- This is a frontend only — there's no contracts folder in this repo, so it expects a donation contract / backend to already exist elsewhere.
- Not to be confused with `hackathon-donation`, which is a separate static donation site.
