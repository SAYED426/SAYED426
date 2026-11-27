# Sayed Ali

**Smart contract developer & independent security researcher.**

I build tools for the parts of EVM code that explorers don't show you — unverified bytecode, proxy upgrade history, compiler metadata — and review protocols independently.

**Focus:** smart contract security · exploring AI security

---

## Projects

### Tools

These tools were built with AI assistance; the design decisions, testing, and review are mine.

| Project | What it does | Stack |
|---|---|---|
| **[proxy-tracker](https://github.com/SAYED426/Proxy-Tracker)** | Turns an upgradeable proxy address into its full implementation history, then diffs bytecode, selectors, ABI and storage layout. Four history engines, CLI + dashboard. | Python · FastAPI · 62 tests |
| **[evm-reverse](https://github.com/SAYED426/evm-reverse)** | Recovers readable Solidity from an unverified on-chain address. | TypeScript · MIT · CI |
| **[ChainGate](https://github.com/SAYED426/ChainGate)** | Classifies an address as EOA, EIP-7702 delegated EOA, or contract, and decodes solc + IPFS metadata from runtime bytecode. | Python · pytest · MIT |
| **[my-ai-auditor](https://github.com/SAYED426/my-ai-auditor)** | Demo audit agent built as a Claude skill: staged recon → hunt → verify → report. | Claude skills |

### Solidity contracts

| Contract | What it does | Chain |
|---|---|---|
| **[BankingSystem](https://github.com/SAYED426/BankingSystem)** | Bank contract: accounts, deposits, withdrawals, and owner-only operations. | Ethereum |
| **[BankingSystem — Flow](https://github.com/SAYED426/BankingSystem-Flow-hackathon)** | The same contract rebuilt for the Flow hackathon. | Flow |

---

## Shadow audits

I do shadow audits to sharpen my skills and gain experience with real codebases. The process is straightforward: pin the commit, read the source, and prove each finding with a test that fails on the vulnerable code. I then compare my results with the contest outcome to see what I caught and what I missed.

### [Rova — token launch platform](https://github.com/SAYED426/shadow-audits/tree/main/reports/rova)

`2025-02` · Sherlock contest · `Base`, `Ethereum` · **2 Medium, both confirmed**

Both findings come from one bug in `Launch.updateParticipation`: a currency-denominated amount written into a token-denominated counter.

| Finding | Effect |
|---|---|
| **M-1** — `maxTokenAmountPerUser` bypassed when the payment currency has fewer decimals than the launch token | user receives 4000 tokens against a 3000 cap |
| **M-2** — `userTokens` decremented by a currency amount | allocation is undercounted; a later cancellation underflows and funds are stuck |

[Audit folder in shadow-audits](https://github.com/SAYED426/shadow-audits/tree/main/reports/rova) · [Report + runnable PoCs](https://github.com/SAYED426/shadow-audits/blob/main/reports/rova/report.md) · [Source at the audited commit](https://github.com/SAYED426/shadow-audits/tree/main/codebases/rova)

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
