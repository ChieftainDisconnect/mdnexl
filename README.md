> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# staking-rewards

A staking rewards pool modeled on Synthetix's `StakingRewards`: a fixed amount of reward tokens distributed among all stakers over a period.

The key point is that this is O(1) per user. A naive approach would pay N stakers with N transfers on every reward tick. Instead, the contract tracks a single cumulative `rewardPerToken` value, and each account stores the last value it saw; `earned` is the difference. There is no loop and no per-user bookkeeping on the hot path.

## Model

- `notifyRewardAmount(reward, duration)` pulls the reward tokens up front and sets `rewardRate = reward / duration`. Funding up front is what keeps the per-second rate solvent.
- `stake` / `withdraw` move the staking token and snapshot the caller's reward position through the `updateReward` modifier.
- `earned(account)` is the live claimable amount.
- `getReward` pays it out; `exit` withdraws everything and then calls getReward.

## Known behaviours to understand before reuse

- **Rounding leaves dust.** Integer division in `rewardPerToken` leaves a few wei behind; this is expected and matches the original implementation.
- **No lock-up.** Stake and withdraw are always available. Adding a lock changes the reward maths because the snapshot must happen at unlock time.
- **`rewardRate` truncates.** If `reward < duration`, then `rewardRate` is zero and nothing accrues. Fund realistically or use a larger scaling factor.
- **Token transfers use a low-level call** so the contract works with non-standard ERC-20s that return no data. It does not protect against reentrant tokens.

## Development

```bash
forge install foundry-rs/forge-std
forge test -vvv
```

## License

MIT

---

**📡 free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
