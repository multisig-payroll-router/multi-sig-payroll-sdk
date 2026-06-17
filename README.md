# multi-sig-payroll-sdk
Type-safe TypeScript SDK wrapper to easily compile transaction envelopes and bundle administrative signatures for the Multi-Sig Payroll Router.

# Multi-Sig Payroll Router SDK

The official client-side TypeScript SDK wrapper for interacting with the Multi-Sig Payroll Router smart contract on the Stellar network. This package allows developers and automated scripts to easily fetch payroll states, compile transaction envelopes, bundle multiple administrative signatures, and broadcast payloads to Stellar RPC nodes.

## Features
- **Type-Safe Contract Bindings:** Full TypeScript support for contract parameters, storage structures, and function calls.
- **Auth Bundle Assembly:** Helper utilities to serialize and wrap individual administrative signatures into a unified execution payload.
- **Stellar RPC Wrapper:** Out-of-the-box integration with `stellar-sdk` for parsing ledger states and tracking broadcasted transactions.

## Tech Stack
- TypeScript
- `@stellar/stellar-sdk`
- Node.js / Bun

## Installation
```bash
npm install multi-sig-payroll-sdk
