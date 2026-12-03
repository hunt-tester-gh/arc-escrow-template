# Arc Escrow Template

Production-ready escrow payments template for Arc: USDC payouts with milestone release, built with Foundry.

## Setup

This project uses bun for tooling. After cloning a fresh environment:

    bun install
    forge build
    forge test

## Structure
- `contracts/Escrow.sol` — the escrow contract
- `script/` — deployment scripts
- `AGENTS.md` — notes for AI coding assistants working in this repo
