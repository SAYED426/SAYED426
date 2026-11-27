# Sayed 👋

**Smart contract security researcher.** I audit Solidity, break it, and publish the proof.

[**Audit Portfolio →**](https://github.com/SAYED426/shadow-audits) · [X](https://x.com/SAYED_701) · [Zealynx](https://academy.zealynx.io/profile/0xSayed)

---

## 🛡️ Audits

Each review pins the source to the audited commit and ships a self-contained Foundry test, so any finding can be reproduced before it is believed.

### Rova — token launch platform

`Base` · `Ethereum` · `2025-02` · **2 Medium**

One root cause in `Launch.updateParticipation`: a **currency-denominated** amount written into a **token-denominated** counter. Two exploitable outcomes.

| ID | Finding |
|:--:|---|
| **M-1** | `maxTokenAmountPerUser` bypassed when the payment currency has fewer decimals than the launch token |
| **M-2** | `userTokens` decremented by a currency amount, locking user funds |

[Report](https://github.com/SAYED426/shadow-audits/blob/main/reports/rova/report.md) · [PoCs](https://github.com/SAYED426/shadow-audits/tree/main/codebases/rova/test) · [Source](https://github.com/SAYED426/shadow-audits/tree/main/codebases/rova)

---

## 🔬 Projects

* **[evm-reverse](https://github.com/SAYED426/evm-reverse)** — reverse-engineer EVM bytecode into readable Solidity.
* **[my-ai-auditor](https://github.com/SAYED426/my-ai-auditor)** — AI-assisted auditing workflow for Solidity.
* **[BankingSystem](https://github.com/SAYED426/BankingSystem)** — deposits, withdrawals, and transfers, with the accounting to match.
* **[Banking System — Flow Hackathon](https://github.com/SAYED426/BankingSystem-Flow-hackathon)** — blockchain banking system built for the Flow Hackathon.

## 🧰 Toolbox

| | |
|---|---|
| **Languages** | Solidity · Bash |
| **Tooling** | Foundry · Slither · Remix · Git |
| **Focus** | Accounting invariants · access control · decimal and unit handling · DeFi mechanics |

## ✍️ Writing

* **[Flash Loan Attacks: How They Work and How to Defend Against Them](https://hackenproof.com/blog/flash-loan-attack)** — HackenProof

## 📚 Currently

Advanced smart contract security · DeFi protocol architecture · AI security and agent workflows

## 📫 Contact

X — [@SAYED_701](https://x.com/SAYED_701)
