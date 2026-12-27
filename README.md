<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Invarion: Reserve-backed yield farming for Base" width="100%">
</picture>

Invarion is a yield farming protocol being built for Base. Projects fund reward programs, and depositors earn those rewards by staking tokens. A contract called the Reserve holds WETH behind the token IV. IV can be redeemed for its share of that backing, less a fee. Each safety claim is written as a numbered property, and each property shows the level of evidence it has reached.

> [!IMPORTANT]
> **Pre-release.**
> - Nothing is deployed. There has been no external audit.
> - The proofs are about a mathematical model, not about the contract code.
> - The contracts, the safety standard, the proofs and the reference model are being prepared for release. They are not in this repository yet.

## The System

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/system-dark.svg">
  <img src="assets/system-light.svg" alt="Depositors stake in the Farm Core. Projects pay reward budgets into the Reward Escrow. Launch fees are sold in the Fee Auction for WETH, which goes to the Reserve. The Reserve mints IV to buyers, stakers and the owned pool, and pays WETH for redeemed IV." width="720">
</picture>

The Reserve keeps three amounts apart. Only backing counts in the redemption floor, which is backing divided by the supply of IV. The rules for selling IV at launch, and for when a new stake begins to earn, are not settled. The diagram shows the contracts as they stand.

## One Epoch Step

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/epoch-step-dark.svg">
  <img src="assets/epoch-step-light.svg" alt="Anyone calls the epoch step. It reverts if it is too early. Otherwise it counts new WETH, tries a liquidity step and tries a growth step. A skipped step leaves its amount where it was." width="720">
</picture>

Anyone can make this call, at most once in each epoch. If there is no WETH to use, no IV is minted.

## Where A Counted Amount Goes

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/counted-amount-dark.svg">
  <img src="assets/counted-amount-light.svg" alt="The required backing of a purchase goes straight to backing. Every other amount is split once: a share to pending liquidity, the rest to excess. A growth step moves excess to backing. A liquidity step moves pending liquidity to the owned pool and to backing." width="720">
</picture>

WETH that is not required backing is split once, when it is counted. Growth for stakers comes only from WETH that arrives. It can fall to zero.

**Limits.** The floor is an amount of WETH, not a price in money. No property protects a market price. A buyer who pays more than the floor can lose the difference. The legal classification of IV needs legal advice.

## Evidence

The standard has 101 properties. Levels on 27 December 2026:

| Level | What It Means | Properties |
|---|---|---:|
| Stated | Written as a formal statement | 85 |
| Tested | Named tests pass on the compiled contracts, with a full record | 0 |
| Model-Proven | A machine-checked theorem about a mathematical model | 16 |
| Bytecode-Checked | A symbolic or bounded check of the compiled code passes | 0 |
| Bytecode-Proven | A machine-checked proof about the compiled code, for all inputs | 0 |

A property made of parts takes the lowest level among them. Of the 85 Stated properties, 25 have at least one part that is Model-Proven.

<details>
<summary>Levels by group</summary>

| Group | Subject | Stated | Model-Proven |
|---|---|---:|---:|
| A | Farm Core | 17 | 3 |
| B | Reward Escrow | 8 | 7 |
| C | Standard Reward Module | 9 | 3 |
| D | Requirements for tokens | 12 | 0 |
| M | Requirements for reward modules | 8 | 0 |
| E | Reserve and IV | 24 | 3 |
| F | Whole system | 7 | 0 |

</details>

The proven results on properties E2, E4, E5, E16, E20, E24 and E25, which concern the Reserve and IV, have this scope:

> Proven for a model whose steps have the shape of the contract's calls. That the model describes the contract is a reading of the source, not proven and not yet tested. The model leaves out skipped steps, the team part of the growth mint, the order of external calls and the 128-bit storage of amounts.

## What Will Be Here

| Part | Content |
|---|---|
| Contracts | Source, tests and deployment scripts |
| Safety standard | The 101 properties, their assumptions and levels |
| Proofs | The mathematical model and its theorems |
| Reference model | A program that follows the design rules. Its runs are simulations, not forecasts |

A claim can then be checked in three steps:

1. Find the property and its level on this page.
2. Follow the link to its exact statement in the standard.
3. Open the test or proof named there, and run its command.

## Security

Please report a vulnerability in private. See [SECURITY.md](SECURITY.md).

## Licences

Planned: Business Source License 1.1 for the contracts, MIT for the interfaces, the proofs and the reference model, CC0 for the safety standard, CC BY 4.0 for documentation text and diagrams. All rights are reserved for the name and the artwork. Licensor: Invarion Labs (Cayman Islands). See [LICENSE-NOTICE.md](LICENSE-NOTICE.md).
