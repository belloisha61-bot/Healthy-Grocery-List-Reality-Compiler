# Healthy Grocery List Reality Compiler

> Translates aspirational kale intentions into late-night cereal acquisitions.

## Overview

The Healthy Grocery List Reality Compiler is a blockchain-based system that acknowledges the universal truth: our grocery shopping intentions rarely survive first contact with reality. This project implements smart contracts on the Stacks blockchain using Clarity to track, normalize, and embrace the entropy that governs our eating habits.

## Core Concept

We've all been there. Sunday evening arrives with the best intentions: meal prep containers lined up, grocery list featuring quinoa, spinach, and other virtuous ingredients. Fast forward to Wednesday, and those containers have become archaeological mysteries while you're ordering pizza at midnight.

This system doesn't judge—it **compiles** your grocery reality.

## Smart Contracts

### 1. Cart Virtue Signal Normalizer

**Purpose:** Converts aspirational grocery items into their late-night equivalents based on time-of-day patterns and user history.

**Key Features:**
- Tracks grocery item intentions vs. actual purchases
- Time-based normalization (9pm threshold for reality checks)
- Pattern recognition for recurring virtue-to-vice conversions
- Historical tracking of normalization events

**Example Transformations:**
- `"organic chia seeds"` → `"family-size choco puffs"` (after 9pm)
- `"kale smoothie ingredients"` → `"frozen pizza and ice cream"`
- `"meal prep containers"` → `"takeout loyalty cards"`

### 2. Meal Prep Entropy Engine

**Purpose:** Models and tracks the natural decay of well-intentioned Sunday meal preparations into unidentifiable Wednesday mysteries.

**Key Features:**
- Entropy calculation based on time elapsed since prep
- Container identification tracking (from "Chicken & Veggies" to "Mystery Container #3")
- Confidence scoring for meal recognition
- Entropy threshold alerts when containers reach critical mystery levels

**Entropy Progression:**
- **Sunday (Entropy: 0%)**: "Perfectly labeled grilled chicken with roasted vegetables"
- **Monday (Entropy: 15%)**: "Pretty sure this is the chicken one"
- **Tuesday (Entropy: 40%)**: "Chicken? Or was this the turkey?"
- **Wednesday (Entropy: 75%)**: "Mystery Container - proceed with caution"
- **Thursday (Entropy: 100%)**: "Science experiment - do not open"

## System Architecture

```
┌─────────────────────────────────────────┐
│   Healthy Grocery List Reality Compiler │
└─────────────────┬───────────────────────┘
                  │
        ┌─────────┴─────────┐
        │                   │
        ▼                   ▼
┌───────────────┐   ┌──────────────────┐
│ Cart Virtue   │   │ Meal Prep        │
│ Signal        │   │ Entropy          │
│ Normalizer    │   │ Engine           │
└───────────────┘   └──────────────────┘
        │                   │
        ▼                   ▼
    [Reality]          [Chaos]
```

## Technical Stack

- **Blockchain:** Stacks
- **Language:** Clarity
- **Development Tool:** Clarinet
- **Testing Framework:** Vitest
- **Standards:** SIP-009 compatible patterns

## Getting Started

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) installed
- Node.js (for testing)
- Basic understanding of Clarity and smart contracts

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd Healthy-Grocery-List-Reality-Compiler

# Check contract syntax
clarinet check

# Run tests
npm test
```

### Development Workflow

1. **Check contracts:** `clarinet check`
2. **Run tests:** `npm test`
3. **Deploy locally:** `clarinet integrate`
4. **Console testing:** `clarinet console`

## Usage Examples

### Cart Virtue Signal Normalizer

```clarity
;; Add a virtuous item to your cart
(contract-call? .cart-virtue-signal-normalizer add-cart-item 
  "organic chia seeds" 
  u500)

;; Normalize based on current time
(contract-call? .cart-virtue-signal-normalizer normalize-cart 
  tx-sender 
  u2130) ;; 9:30 PM = 2130 hours
```

### Meal Prep Entropy Engine

```clarity
;; Log a freshly prepared meal
(contract-call? .meal-prep-entropy-engine log-meal-prep
  "Grilled Chicken with Quinoa"
  u1699142400) ;; Sunday prep timestamp

;; Check entropy level days later
(contract-call? .meal-prep-entropy-engine calculate-entropy
  meal-id
  u1699401600) ;; Wednesday timestamp
```

## Contract Functions

### Cart Virtue Signal Normalizer

- `add-cart-item(item-name, price)` - Add grocery item to tracking
- `normalize-cart(user, time-of-day)` - Apply reality normalization
- `get-normalization-history(user)` - View past conversions
- `get-conversion-rate(user)` - Calculate virtue-to-vice ratio

### Meal Prep Entropy Engine

- `log-meal-prep(description, prep-time)` - Record new meal prep
- `calculate-entropy(meal-id, current-time)` - Get entropy percentage
- `update-container-status(meal-id, new-description)` - Track degradation
- `get-mystery-threshold()` - Returns entropy point of no return

## Data Privacy

All shopping and meal prep data is stored on-chain with user-specific mappings. Users maintain full control over their reality compilation data.

## Contributing

Contributions welcome! Whether you've discovered new virtue-signal patterns or entropy acceleration factors, we want to hear about them.

## License

MIT License - Because grocery shopping reality should be free for all to compile.

## Acknowledgments

- To everyone who's ever bought kale with good intentions
- To the midnight snackers who keep it real
- To the mystery containers that taught us humility

## Support

For issues, questions, or to share your own grocery reality compilations, please open an issue on GitHub.

---

**Remember:** This system doesn't make you shop better. It just makes you honest about it. 🥬 → 🍕
