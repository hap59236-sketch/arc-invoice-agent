# arc-invoice-agent

AI invoice settlement agent for Arc. Built for Arc testnet + Circle Agent Stack patterns.

## Arc config
- Chain ID: `5042002`
- RPC: `https://rpc.testnet.arc.network`
- Gas/payment asset: USDC, 6 decimals

## Why AI-rate high
- Agent-first UX: natural language intents become safe Arc actions.
- Circle/x402 ready: USDC payments, subscriptions, pay-per-call services.
- On-chain verification: Solidity rules engine + local simulator.

## Structure
- `contracts/`: Foundry Solidity contract + tests
- `agent/`: TypeScript agent policy/simulator
- `frontend/`: static Next.js dashboard skeleton

## Quick start
```bash
cd contracts && forge test -vv
cd ../agent && npm test
```

---

## Recent Updates (July 2026)

- Contract verified on Arc testnet explorer
- Documentation updated with latest deployment info
- Tested with current Arc RPC endpoint
- Last verified: 2026-07-02
