# MystiFi Enchanted Contract 🔮✨

*A magical DeFi ecosystem where wizards cast spells, stake crystals, and govern through arcane wisdom*

## Overview

MystiFi is an innovative DeFi protocol built on the Stacks blockchain that gamifies traditional staking and governance mechanisms through a rich fantasy theme. Users become wizards who channel mystical energies (stake STX), harvest crystals (earn rewards), and participate in arcane governance through the Wizards Council.

## ⚡ Key Features

### 🧙‍♂️ **Wizard Progression System**
- **Power Realms**: Apprentice → Adept → Master tiers with increasing spell multipliers
- **Arcane Influence**: Accumulate governance power through crystal harvesting
- **Spell Amplifiers**: Enhanced rewards based on power tier and ward periods

### 🔮 **Crystal Formation & Staking**
- **Mystical Energy Channeling**: Stake STX as "spell power"
- **Ward Periods**: Lock periods that provide spell multiplier bonuses
- **Essence Resonance**: Continuous reward generation while crystals are formed
- **Ritual Cycles**: 24-hour unstaking cooldown period

### 💎 **MYSTIC-CRYSTAL Token**
- **Reward Token**: Earned through essence resonance
- **Governance Power**: Crystals contribute to arcane influence
- **Harvestable**: Claim rewards at any time during staking

### 🏛️ **Wizards Council (Governance)**
- **Mystic Proposals**: Create governance proposals with arcane influence
- **Spirit Voting**: Vote with weighted arcane influence
- **Minimum Requirements**: 10,000 arcane influence to create proposals

## 🎯 How It Works

### 1. **Becoming a Wizard**
```clarity
;; Initialize your wizard profile by casting your first spell
(cast-into-mysticism spell-power ward-period)
```

### 2. **Power Realms & Multipliers**
- **Apprentice Realm** (1M+ STX): 1.0x base spell multiplier
- **Adept Realm** (5M+ STX): 1.5x spell multiplier  
- **Master Realm** (10M+ STX): 2.0x spell multiplier

### 3. **Ward Period Bonuses**
- **No Warding** (0 blocks): 1.0x multiplier
- **Standard Warding** (3+ days): 1.25x multiplier
- **Extended Warding** (6+ days): 1.5x multiplier

### 4. **Reward Calculation**
```
Daily Crystals = (Staked STX × Base Rate × Spell Amplifier) / 100
```
- Base Rate: 5% annually (0.0137% daily)
- Spell Amplifier: Power Realm × Ward Period bonuses

## 🚀 Getting Started

### Prerequisites
- Stacks wallet (Leather, Xverse, etc.)
- STX tokens for staking
- Understanding of lock-up periods

### Basic Usage Flow

1. **Cast Into Mysticism** (Stake)
   ```clarity
   (cast-into-mysticism u5000000 u4320) ;; Stake 5 STX with 3-day ward
   ```

2. **Harvest Crystals** (Claim Rewards)
   ```clarity
   (harvest-mystic-crystals) ;; Claim accumulated MYSTIC-CRYSTAL tokens
   ```

3. **Begin Ritual Cycle** (Start Unstaking)
   ```clarity
   (begin-ritual-cycle u5000000) ;; Initiate 24-hour cooldown
   ```

4. **Materialize** (Complete Unstaking)
   ```clarity
   (materialize-from-mysticism) ;; Withdraw STX after ritual cycle
   ```

## 📊 Contract Functions

### Core Staking Functions

| Function | Description | Parameters |
|----------|-------------|------------|
| `cast-into-mysticism` | Stake STX with optional ward period | `power: uint`, `ward-period: uint` |
| `begin-ritual-cycle` | Initiate unstaking process | `power: uint` |
| `materialize-from-mysticism` | Complete unstaking after cooldown | None |
| `harvest-mystic-crystals` | Claim accumulated rewards | None |

### Governance Functions

| Function | Description | Parameters |
|----------|-------------|------------|
| `create-mystic-proposal` | Create governance proposal | `enchantment-plan: string`, `voting-rituals: uint` |
| `cast-spirit-vote` | Vote on proposal | `proposal-id: uint`, `support-spirit: bool` |

### Read-Only Functions

| Function | Description | Returns |
|----------|-------------|---------|
| `get-wizard-profile` | Get wizard stats | Wizard profile data |
| `get-crystal-formation` | Get staking details | Crystal formation data |
| `get-tower-stats` | Get protocol statistics | Tower statistics |
| `get-pending-crystals` | Calculate unclaimed rewards | Pending crystal amount |
| `can-materialize` | Check if unstaking is ready | Boolean |

## 🏗️ Architecture

### Data Structures

#### Wizard Profiles
```clarity
{
    total-essence: uint,           ;; Lifetime rewards earned
    astral-pressure: uint,         ;; Reserved for future features
    wisdom-index: uint,            ;; Reserved for future features
    last-materialized: uint,       ;; Last unstaking block
    current-channeled: uint,       ;; Currently staked amount
    crystal-hoard: uint,           ;; Total crystals collected
    arcane-influence: uint,        ;; Governance voting power
    power-tier: uint,              ;; Current power realm (1-3)
    spell-amplifier: uint          ;; Current reward multiplier
}
```

#### Crystal Formations
```clarity
{
    crystal-size: uint,            ;; Staked STX amount
    formation-block: uint,         ;; Staking start block
    last-resonance: uint,          ;; Last reward claim block
    ward-period: uint,             ;; Lock period in blocks
    ritual-start: (optional uint), ;; Unstaking initiation block
    essence-accumulated: uint       ;; Total rewards earned
}
```

## 🔒 Security Features

### Emergency Controls
- **Tower Sealing**: Master can pause staking during emergencies
- **Shadow Alerts**: Warning system for potential issues
- **Access Controls**: Master-only administrative functions

### Safety Mechanisms
- **Minimum Staking**: 1M minimum STX requirement
- **Ritual Cycles**: 24-hour unstaking cooldown prevents flash loans
- **Ward Validation**: Lock periods are enforced and validated

## 📈 Tokenomics

### MYSTIC-CRYSTAL Token
- **Type**: SIP-010 Fungible Token
- **Supply**: Unlimited (inflationary)
- **Emission**: 5% annual base rate with multipliers
- **Utility**: Governance voting power

### Reward Distribution
- Base annual yield: 5% in MYSTIC-CRYSTAL tokens
- Enhanced yields through power realms (up to 2x)
- Additional bonuses for longer lock periods (up to 1.5x)
- Maximum theoretical APY: ~15% for Master tier with extended warding

## 🛣️ Roadmap

### Phase 1: Core Protocol ✅
- Basic staking and rewards
- Power realm system
- Ward period bonuses
- Governance framework

### Phase 2: Enhanced Features (Planned)
- Advanced spell types
- Cross-realm interactions
- Enhanced governance mechanisms
- Integration with other Stacks protocols

### Phase 3: Ecosystem Expansion (Future)
- NFT wizard avatars
- Magical item marketplace
- Multi-chain bridge spells
- Advanced DeFi primitives

## 🔧 Development

### Prerequisites
- Clarinet CLI
- Stacks blockchain testnet/mainnet access
- Node.js for frontend integration

### Testing
```bash
clarinet test
clarinet check
```

### Deployment
```bash
clarinet deploy --network testnet
clarinet deploy --network mainnet
```

## 📜 Smart Contract Details

- **Language**: Clarity
- **Network**: Stacks Blockchain
- **Contract Type**: SIP-010 Token + DeFi Protocol
- **Audit Status**: Community reviewed (formal audit recommended)

## ⚠️ Risks & Disclaimers

- **Smart Contract Risk**: Potential bugs or vulnerabilities in contract code
- **Lock-up Risk**: Staked funds are locked during ward periods
- **Governance Risk**: Protocol parameters can be changed through governance
- **Market Risk**: Token values may fluctuate
- **Experimental**: This is a novel DeFi primitive - use at your own risk
