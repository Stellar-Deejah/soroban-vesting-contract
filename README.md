# ⏳ Soroban Vesting Contract

A production-ready token vesting system built on Soroban. Define cliff
periods, linear release schedules, and per-beneficiary grants — all
enforced on-chain with no intermediaries.

Built for founders allocating team tokens, DAOs running grant programs,
and protocols distributing ecosystem incentives. Ships with the contract,
a visual dashboard, and a CLI for scripted deployments.

---

## 🏗️ Technical Architecture

- **Vesting Contract:** Rust + Soroban SDK — supports cliff + linear
  vesting, multiple concurrent beneficiaries, revocable and irrevocable
  grant modes, and event emission at each release. Admins can add
  beneficiaries after deployment; revoked grants return unvested tokens
  to the admin.
- **Dashboard:** Next.js 14 + Tailwind CSS — visual timeline component
  showing vested vs unvested amounts, cliff countdown timer, beneficiary
  management for admins, and a release button for beneficiaries to claim
  unlocked tokens
- **CLI:** TypeScript + `@stellar/stellar-sdk` — `create`, `release`,
  `revoke`, and `info` commands for fully scripted vesting operations,
  useful for DAO multisig workflows
- **Schedule Models:** Documented in `docs/VESTING_MODELS.md` — covers
  cliff-only, linear, and stepped release patterns

---

## 🌊 Drips Wave Program

This repository participates in the **Drips Wave Program**. Earn real
rewards for contributing to open-source Stellar infrastructure.

### How to Participate

**Step 1 — Register**
Visit [drips.network/wave/stellar](https://www.drips.network/wave/stellar)
and sign in with GitHub.

**Step 2 — Pick an Issue**
All Wave-eligible issues carry a complexity label:

| Label | Base Points | Typical Tasks |
|---|---|---|
| `wave:trivial` | 100 pts | CLI help text, error messages, doc improvements |
| `wave:medium` | 300 pts | New dashboard component, stepped vesting model |
| `wave:high` | 600 pts | Bulk beneficiary import, contract upgrade, e2e tests |

**Step 3 — Apply Before Starting**
Click **Apply** on the Drips Wave dashboard for your chosen issue.
Only begin coding after maintainer approval.

**Step 4 — Submit a PR**
Run `cargo test` for contract changes and `npm test` for frontend/CLI.
Reference the issue number in your PR description.

**Step 5 — Collect Rewards**
Points are recorded when your PR is merged and resolved on Drips.
Rewards are distributed proportionally at Wave end. Complete KYC
on Drips before withdrawing earnings.

> 💡 The CLI commands are self-contained TypeScript functions — a great
> starting point for contributors new to the Soroban ecosystem.

---

## 📁 Project Structure
```
soroban-vesting-contract/
├── contracts/vesting/
│   └── src/
│       ├── lib.rs              # Contract entry point
│       ├── schedule.rs         # Vesting schedule calculations
│       ├── cliff.rs            # Cliff period enforcement
│       ├── beneficiary.rs      # Beneficiary grant storage
│       ├── release.rs          # Token release and claim logic
│       ├── events.rs           # VestingCreated / TokensReleased events
│       └── errors.rs           # Error codes
├── frontend/src/
│   ├── components/
│   │   ├── VestingSchedule/    # Visual timeline of vested amounts
│   │   ├── CliffTimer/         # Countdown to cliff date
│   │   ├── BeneficiaryList/    # Admin view of all grant recipients
│   │   └── ReleaseButton/      # Claim unlocked tokens
│   ├── hooks/                  # useVesting, useBeneficiary, useRelease
│   └── pages/                  # Dashboard, Create Grant, Beneficiary View
├── cli/src/
│   ├── commands/               # create, release, revoke, info
│   └── utils/                  # Stellar SDK helpers, config loader
├── scripts/                    # Deploy and testnet seed scripts
├── docs/                       # Contract API, vesting models, architecture
└── README.md
```

## ⚡ Quick Start

**Deploy and create a vesting schedule via CLI:**
```bash
npm install -g soroban-vesting-cli

# Deploy the contract
vesting deploy --network testnet --token CONTRACT_ID

# Create a grant: 100,000 tokens, 6-month cliff, 24-month linear vest
vesting create \
  --beneficiary GABC...XYZ \
  --amount 100000 \
  --cliff 180 \
  --duration 730 \
  --network testnet
```

**Release vested tokens:**
```bash
vesting release --beneficiary GABC...XYZ --network testnet
```

## 🤝 Contributing

Claim issues via the Drips Wave dashboard before opening a PR.
See `docs/VESTING_MODELS.md` for the full schedule calculation spec.