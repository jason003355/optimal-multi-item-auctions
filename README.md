# Optimal Multi-Item Auctions and the Cost of Dominant Strategies

**Zihang Yin** · Nankai University

[Paper (PDF)](Yin-2026-Optimal-Multi-Item-Auctions.pdf) · [Lean 4 proof](UniformAuctionVerified.lean) · [Zenodo v1 and verification files](https://doi.org/10.5281/zenodo.25143133)

I extend Myerson's virtual value approach to multi-item auctions with independent uniform values. A seller offers one unit of each of $d \ge 2$ goods to $n \ge 2$ buyers with additive preferences. Each buyer's value for each good is drawn independently from the uniform distribution on $[0,1]$.

## Main results

In this setting, I address both questions posed by [Yao (2017)](https://doi.org/10.1145/3033274.3085120).

1. **BIC versus DSIC.** For all $n,d \ge 2$, I prove that the maximum expected revenue under Bayesian incentive compatibility (BIC) strictly exceeds the supremum under dominant-strategy incentive compatibility (DSIC). Both benchmarks impose interim individual rationality.
2. **Computing optimal BIC revenue.** I construct an optimal BIC auction and give a method for computing its expected revenue to any desired precision, with a provable error bound.

Even under DSIC, the seller can earn strictly more than by selling the goods separately in second-price auctions with a reserve of $1/2$.

$$
R_{\mathrm{BIC}} > R_{\mathrm{DSIC}} > R_{\mathrm{Separate}}.
$$

## The optimal auction

Each buyer's full bid vector determines a score for each good. When the highest score is positive, the seller awards the good to a top scorer, breaking ties by lottery. I give finite sums that approximate the scores uniformly over all bids. Truthful buyers never pay more than the value of what they receive.

**Exclusion.** In every optimal BIC auction, exactly $1/(d+1)$ of each buyer's types have no chance of winning any good. With two goods, this fraction is one third, regardless of the number of buyers.

**Why the gap arises.** Every optimal BIC auction exhibits a reversal that DSIC rules out. Holding rivals' bids fixed, a buyer can go from winning just one good to winning nothing by bidding more for that good and less for the others.

**Competition.** For fixed $d$, the revenue gap between BIC and DSIC is at most $d/(n+1)$ and vanishes as $n$ grows. Yet in every optimal BIC auction, the worst-case gain from deviating after seeing rivals' bids stays bounded away from zero. With two goods, the lower bound is $\sqrt{2}/6$ and doubles to $\sqrt{2}/3$ under ex post individual rationality.
