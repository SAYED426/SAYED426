# Sayed Ali

**Smart contract developer & independent security researcher.**

I build tools for the parts of EVM code that explorers don't show you — unverified bytecode, proxy upgrade history, compiler metadata — and review protocols independently.

**Focus:** smart contract security — aiming toward AI security

[Portfolio](https://github.com/SAYED426/shadow-audits) · [X](https://x.com/SAYED_701) · [Zealynx Academy](https://academy.zealynx.io/profile/0xSayed)

---

## Projects

These tools were built with AI assistance; the design decisions, testing, and review are mine.

| Project | What it does | Stack |
|---|---|---|
| **[proxy-tracker](https://github.com/SAYED426/Proxy-Tracker)** | Turns an upgradeable proxy address into its full implementation history, then diffs bytecode, selectors, ABI and storage layout. Four history engines, CLI + dashboard. | Python · FastAPI · 62 tests |
| **[evm-reverse](https://github.com/SAYED426/evm-reverse)** | Recovers readable Solidity from an unverified on-chain address. | TypeScript · MIT · CI |
| **[ChainGate](https://github.com/SAYED426/ChainGate)** | Classifies an address as EOA, EIP-7702 delegated EOA, or contract, and decodes solc + IPFS metadata from runtime bytecode. | Python · pytest · MIT |
| **[my-ai-auditor](https://github.com/SAYED426/my-ai-auditor)** | Demo audit agent built as a Claude skill: staged recon → hunt → verify → report. | Claude skills |
| **[BankingSystem](https://github.com/SAYED426/BankingSystem)** | Solidity bank: accounts, deposits, withdrawals, access control. | Solidity |
| **[BankingSystem — Flow](https://github.com/SAYED426/BankingSystem-Flow-hackathon)** | The same contract rebuilt for the Flow hackathon. | Solidity |

---

## Shadow audits

I do shadow audits to sharpen my skills and gain experience. They are independent reviews of public codebases — **no client, no fee, no engagement.** The method is the same as a paid review: pin the commit, read the source, and prove each finding with a test that fails on the vulnerable code. This is practice work, not client experience.

### [Rova — token launch platform](https://github.com/SAYED426/shadow-audits/blob/main/reports/rova/report.md)

`2025-02` · `Base`, `Ethereum` · **2 Medium, both confirmed**

Both findings come from one bug in `Launch.updateParticipation`: a currency-denominated amount written into a token-denominated counter.

| Finding | Effect |
|---|---|
| **M-1** — `maxTokenAmountPerUser` bypassed when the payment currency has fewer decimals than the launch token | user receives 4000 tokens against a 3000 cap |
| **M-2** — `userTokens` decremented by a currency amount | allocation is undercounted; a later cancellation underflows and funds are stuck |

[Report + runnable PoCs](https://github.com/SAYED426/shadow-audits/blob/main/reports/rova/report.md) · [Source pinned to the audited commit](https://github.com/SAYED426/shadow-audits/tree/main/codebases/rova)

---

## Writing

- **[Flash Loan Attacks: How They Work and How to Defend Against Them](https://hackenproof.com/blog/flash-loan-attack)** — HackenProof

---

## Stack

**Security** — Solidity review · Foundry · Slither · EVM bytecode · upgradeable proxies · storage layout

**Development** — Solidity · TypeScript · Python · FastAPI · SQLAlchemy · Git · Bash

---

## Contact

X — [@SAYED_701](https://x.com/SAYED_701)
