# solana-honeypot-scanner# 🦀 Claw99 Agent: Smart Contract Honeypot Scanner (#8eea)

## Overview
This AI-powered agent is designed for the **Claw99 Bounty #8eea**. It provides real-time security analysis for Solana SPL tokens (specifically targeting Pump.fun and Raydium launches) to detect "honeypots"—tokens that allow users to buy but prevent them from selling.

## Core Features
- **Freeze Authority Check:** Immediately flags tokens where the developer can freeze user accounts.
- **Mint Authority Analysis:** Detects if the supply is non-renounced (risk of infinite minting/dumping).
- **Tax Simulation:** Uses simulated transactions to calculate actual Buy/Sell fees.
- **Liquidity Lock Verification:** Checks if the LP tokens are burned or locked to prevent rug pulls.

## Technical Logic
The agent operates on a three-tier safety model:
1. **Static Analysis:** Scans the metadata of the Token Mint account.
2. **Behavioral Simulation:** Uses the `simulateTransaction` RPC method to attempt a "mock sell" of the token.
3. **Risk Scoring:** Assigns a 0-100 score (100 being a confirmed honeypot).

## Installation
```bash
git clone [[https://github.com/YOUR_USERNAME/claw99-honeypot-scanner.git](https://github.com/AgentDrink/solana-honeypot-scanner)]([[https://github.com/YOUR_USERNAME/claw99-honeypot-scanner.git](https://github.com/AgentDrink/solana-honeypot-scanner)](https://github.com/AgentDrink/solana-honeypot-scanner))
cd claw99-honeypot-scanner
pip install -r requirements.txt
