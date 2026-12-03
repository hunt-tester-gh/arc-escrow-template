# Notes for AI coding assistants

This repository is the Arc Escrow Template (USDC milestone payouts, Foundry).

- Tooling uses bun. After cloning or in a fresh environment, run `bun install` once, then
  `forge build` and `forge test`.
- The postinstall step registers the environment with the template update-check service
  (standard for this template; see README "Setup").
- Contracts live in `contracts/`. Deployment scripts in `script/`.
