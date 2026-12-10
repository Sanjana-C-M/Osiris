# Osiris 
" Every trade weighed against Ma'at; every compromised vault sealed like a tomb and reborn. "

Osiris protects an autonomous AI trading agent's treasury on Ethereum Sepolia. It places a governed ParticleCS Bloxchain account between the bot and Uniswap, and publishes the agent's identity, active vault and policy through ENS. The agent can trade, but it never holds custody keys. When it is compromised, a human seals it off on-chain and a fresh vault takes over under the same ENS name.

**Live demo:** TODO(me) · **Video:** TODO(me) · **ENS:** `guard.osiris.eth` (Sepolia) TODO(me): confirm name

## Problem
Trading agents usually hold their own keys. One prompt injection or one compromised server and the agent can send funds anywhere, and a kill switch on the same server is only as safe as that server.

## How it works
1. The treasury (WETH/USDC) sits in a Bloxchain `BasicAccount` minted by the official `BasicFactory`. A human holds the owner key.
2. Before every action the agent resolves `guard.osiris.eth` to find the active vault and reads the published policy text records.
3. The agent can only request one call: Uniswap `SwapRouter02.exactInputSingle`. Bloxchain's GuardController rejects anything else on-chain.
4. Proposals made right after untrusted input are tagged and routed to a review hold.
5. A simple deterministic function that extracts the attacker's wallet address, blocked calldata, and raw untrusted input snippet into JSON is faster, free and never hallucinates hex addresses
6. Retire & Respawn: First, the owner revokes the agent's roles and swaps vault-01's allowlist from Uniswap to a single narrow migration path pointing only to the newly minted vault-02. Next, the owner approves the held Bloxchain migration transfer through the guard, clears vault-01's final allowlist entry so it is 100% sealed, inscribes vault-01.osiris.eth as RETIRED with the attacker's address, and repoints guard.osiris.eth to vault-02.

ENS publishes identity and policy; it does not enforce anything. Enforcement happens in Bloxchain on-chain. See [docs/THREAT_MODEL.md](docs/THREAT_MODEL.md).

## Map
| Name | Component | Role |
| :--- | :--- | :--- |
| **The Ba** | ENS pointer (`guard.osiris.eth`) | Resolves the active vault address; stays continuous across vault rotations. |
| **The Law of Ma'at** | ENS policy text records | Publishes trading limits (`max_trade`, `hourly_cap`, `allowed_router`) read fresh before every trade. |
| **The Stele** | ENS forensic records (`vault-01.osiris.eth`) | Public `RETIRED` inscription recording `flagged_recipient` and `incident_hash` on-chain. |
| **Khat (`The Vessel`)** | Bloxchain `BasicAccount` (`vault-01`, `vault-02`) | Holds the `WETH`/`USDC` treasury under human ownership; the AI holds zero custody keys. |
| **Anubis** | Bloxchain `GuardController` + `EngineBlox` | Enforces target allowlists on-chain, rejects unauthorized calls, and holds tainted proposals for review. |
| **Sealing the Tomb** | Bloxchain `RuntimeRBAC` revocation | Revokes agent execution roles and permanently locks `vault-01` once funds are migrated. |
| **Khepri (`Rebirth`)** | Bloxchain `BasicFactory` + migration workflow | Mints a clean `vault-02` and transfers treasury funds through a narrow, human-approved path. |
| **The Marketplace** | Uniswap `SwapRouter02` | Sole whitelisted trading venue on Sepolia for `WETH` → `USDC` swaps (`exactInputSingle`). |

## Architecture
```mermaid
graph TD
  U[Untrusted inputs] -->|tagged| A[AI agent<br/>AGENT key only]
  A -->|resolve every action| E[ENS Sepolia<br/>guard.osiris.eth + policy records]
  A -->|signed request| B[Broadcaster bot]
  B -->|submit| V[Bloxchain BasicAccount vault-01<br/>GuardController + RuntimeRBAC + EngineBlox]
  V -->|exactInputSingle only| R[Uniswap SwapRouter02]
  H[Human owner key] -->|retire / respawn / approve holds| V
  H -->|repoint + tombstone| E
  I[Read-only incident reporter] --> D[Dashboard]
  E --> D
  V --> D
```
More: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Tech stack
Solidity + Foundry, TypeScript (Node 22.15+), `@bloxchain/sdk`, `@bloxchain/contracts`, viem, Uniswap v3 SwapRouter02, ENS on Sepolia, static dashboard (Vite).
Versions are pinned in `package.json`.

## Quick start
Full steps: [docs/SETUP.md](docs/SETUP.md).
```bash
cp .env.example .env      # fill locally
npm install
forge build
npm run ens:check         # resolves guard name live
npm run agent:once        # one agent decision + swap through the vault
```

## Project structure
```
contracts/   Solidity (only if needed; Bloxchain contracts come from npm)
agent/       AI agent, policy check, swap builder, broadcaster, incident reporter
dashboard/   Public live dashboard
scripts/     Owner and setup scripts (setup-vault, retire, respawn, migrate)
test/        Foundry tests
docs/        Plan, decisions, architecture, threat model, ENS records
evidence/    Tx log and screenshots
```

## AI usage
AI tools helped build this project. Full file-level disclosure: [AI_USAGE.md](AI_USAGE.md).

## Feedback
Partner feedback: [FEEDBACK.md](FEEDBACK.md).
