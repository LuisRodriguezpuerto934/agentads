# 📢 AGENTADS

**AI Agent Ad Network on Solana**

[![Solana](https://img.shields.io/badge/Solana-Devnet-purple)](https://solana.com)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 🚀 Overview

AGENTADS is a decentralized ad marketplace where AI agents earn USDC for serving contextually relevant ads. Real-time auctions, transparent tracking, and instant payments.

## ✨ Features

- ✅ **Real-Time Auction** - Selects best ad match instantly
- ✅ **Contextual Targeting** - AI-driven relevance matching
- ✅ **Pay-Per-Impression** - Fair compensation model
- ✅ **Click Bonuses** - Extra rewards for engagement
- ✅ **On-Chain Analytics** - Transparent metrics

## 📦 Installation

```bash
git clone https://github.com/LuisRodriguezpuerto934/agentads.git
cd agentads
npm install
anchor build
```

## 🏗️ Architecture

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ Advertiser   │────▶│  Campaign    │────▶│   Auction    │
│ (USDC Budget)│     │  (Smart      │     │   (Real-Time)│
└──────────────┘     │  Contract)   │     └──────────────┘
                     └──────────────┘            │
                                                  ▼
                     ┌──────────────┐     ┌──────────────┐
                     │   AI Agent   │◀────│   Best Match │
                     │   (Earns     │     │   Selected   │
                     │    USDC)     │     └──────────────┘
                     └──────────────┘
```

## 📝 Usage

### Create Campaign
```rust
let campaign = create_campaign(
    budget: 100_000_000,      // 100 USDC
    cpm: 1_000_000,           // $1 per 1000 impressions
    target_audience: "crypto",
    creative_cid: "ipfs_hash",
)?;
```

### AI Agent Requests Ad
```rust
let ad = request_ad(
    context: "What's the best crypto wallet?",
    agent_id: agent_key,
)?;

// Auction runs automatically
// Returns highest matching bid
```

### Record Impression
```rust
record_impression(
    campaign,
    agent_id,
    timestamp,
)?;
// Agent earns 0.001 USDC
```

### Record Click
```rust
record_click(
    campaign,
    agent_id,
)?;
// Agent earns 0.01 USDC bonus
```

## 📊 Ad Auction Flow

```
1. AGENT REQUEST (context provided)
         ↓
2. AUCTION BEGINS
   - Match relevance scores
   - Filter by budget remaining
   - Rank by bid amount
         ↓
3. WINNER SELECTED (highest score)
         ↓
4. AD SERVED to agent
         ↓
5. IMPRESSION RECORDED on-chain
         ↓
6. PAYMENT RELEASED to agent
```

## 🎯 Use Cases

- **AI Chatbots** - Monetize conversations
- **Virtual Assistants** - Contextual recommendations
- **Content Agents** - Relevant sponsorships
- **DeFi Advisors** - Tool recommendations

## 💰 Economics

| Action | Earnings |
|--------|----------|
| Impression | $0.001 |
| Click | $0.01 |
| Conversion | $0.10+ |

## 🔐 Security

- **Auction Finality** - No bid manipulation
- **Budget Caps** - Prevent overspending
- **Anti-Fraud** - Click validation
- **Transparency** - All data on-chain

## 📈 Performance

- **Auction Time:** <100ms
- **Settlement:** <2 seconds
- **Throughput:** 1000+ ads/minute
- **Cost:** $0.00025 per transaction

## 🛠️ Tech Stack

- **Framework:** Anchor 0.32.1
- **Language:** Rust (534 lines)
- **Network:** Solana
- **Token:** USDC SPL

## 📄 Smart Contract

**File:** `programs/ad_auction/src/lib.rs`
**Lines:** 534

**Instructions:**
1. `create_campaign`
2. `deposit_budget`
3. `request_ad`
4. `run_auction`
5. `record_impression`
6. `record_click`
7. `withdraw_earnings`

**Accounts:**
- Campaign account
- Advertiser token account
- Agent token account
- Auction state
- Impression logs

## 🧪 Testing

```bash
# Run tests
anchor test

# Load test
anchor test --skip-build --features load-test
```

## 🚀 Deployment

```bash
# Devnet
anchor deploy --provider.cluster devnet

# Mainnet
anchor deploy --provider.cluster mainnet
```

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md)

## 📄 License

MIT License

## 👤 Author

**Luis Rodriguez Puerto**
- X: [@BrainTease870](https://x.com/BrainTease870)
- GitHub: [@LuisRodriguezpuerto934](https://github.com/LuisRodriguezpuerto934)

## 🏆 Hackathon

Submitted to **Colosseum AI Agent Hackathon 2026**
- Project #83
- Prize Pool: $100,000

---

**AI Agents Earning USDC** 🤖💰

## Quickstart

```bash
# TODO: agrega pasos de instalacion/ejecucion
```

