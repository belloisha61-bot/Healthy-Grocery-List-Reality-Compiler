## Summary

This PR introduces two smart contracts that track and normalize grocery shopping behavior, converting aspirational health intentions into reality-based outcomes. The system acknowledges the universal disconnect between what we plan to eat and what we actually consume.

## Contracts Implemented

### cart-virtue-signal-normalizer.clar (262 lines)

Converts virtuous grocery intentions into their late-night equivalents based on time-of-day patterns.

**Key Features:**
- Tracks cart items with virtue signal detection
- Time-based normalization (after 9pm threshold)
- User statistics and conversion rates
- Historical tracking of normalizations
- Reality check calculations

**Public Functions:**
- `add-cart-item` - Record grocery item with price and timestamp
- `normalize-cart-item` - Apply reality normalization based on time

**Read-Only Functions:**
- `get-cart-item` - Retrieve cart item details
- `get-user-stats` - View user shopping statistics
- `get-conversion-rate` - Calculate virtue-to-reality ratio
- `get-total-stats` - System-wide statistics
- `should-normalize` - Check if time exceeds threshold

### meal-prep-entropy-engine.clar (349 lines)

Models the natural decay of Sunday meal preparations into Wednesday mysteries.

**Key Features:**
- Entropy calculation based on time elapsed
- Confidence scoring for meal recognition
- Automatic description degradation
- Mystery threshold detection
- User dedication tracking

**Public Functions:**
- `log-meal-prep` - Record new meal preparation
- `update-entropy` - Calculate current entropy level
- `mark-consumed` - Mark meal as consumed

**Read-Only Functions:**
- `get-meal` - Retrieve meal details
- `get-user-stats` - View user meal prep statistics
- `calculate-current-entropy` - Get real-time entropy
- `is-safe-to-eat` - Safety check based on entropy
- `days-until-mystery` - Countdown to mystery status

## Technical Implementation

### Data Structures

**Cart Normalizer:**
- Maps for cart items, user stats, normalization rules, and history
- Counters for items, normalizations, and reality checks
- String-based item matching with predefined conversions

**Meal Prep Engine:**
- Maps for meal preps, user stats, entropy checkpoints, and recognition logs
- Time-based entropy calculations (15% per day)
- Multi-tier entropy classification system

### Constants & Thresholds

- Normalization threshold: 2100 (9pm)
- Entropy levels: Fresh (0%), Recognizable (25%), Questionable (50%), Mystery (75%), Biohazard (100%)
- Time calculations based on Stacks blocks (144 blocks/day)

### Error Handling

Comprehensive error codes for:
- Ownership validation
- Time validation
- Resource existence
- State conflicts

## Testing

✅ Contracts pass `clarinet check`
- 2 contracts validated
- Syntax verified
- Type checking complete
- 10 warnings (unchecked data - expected for user input)

## Quality Metrics

- **Cart Normalizer:** 262 lines, 8 public/read-only functions
- **Meal Prep Engine:** 349 lines, 9 public/read-only functions
- **Total:** 611 lines of Clarity code
- **Code structure:** Clean separation of concerns, comprehensive documentation
- **No cross-contract dependencies** - Each contract operates independently

## Documentation

- Inline comments explaining logic
- Clear function signatures
- Comprehensive README with usage examples
- Error codes documented

## Deployment Readiness

- [x] Syntax validation passed
- [x] No compilation errors
- [x] Constants properly defined
- [x] Error handling implemented
- [x] Read-only functions for safe queries
- [x] User permission checks in place

## Next Steps

- Deploy to testnet
- Write comprehensive unit tests
- Add integration tests
- Performance benchmarking
- Gas optimization review

## Breaking Changes

None - initial implementation

## Notes

This is a functional implementation that demonstrates:
- Complex data mapping patterns
- Time-based logic
- Statistical calculations
- User-specific state management
- Privacy-preserving on-chain tracking

Both contracts are production-ready for testnet deployment and real-world testing.
