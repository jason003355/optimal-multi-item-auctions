# Optimal Multi-Item Auctions and the Cost of Dominant Strategies

**Zihang Yin** · Nankai University

[Paper (PDF)](Yin-2026-Optimal-Multi-Item-Auctions.pdf) · [Lean 4 proof](UniformAuctionVerified.lean) · [Zenodo v1 and verification files](https://doi.org/10.5281/zenodo.25143133)

A seller offers one unit of each of $d \ge 2$ goods to $n \ge 2$ buyers with additive preferences. Each buyer's value for each good is drawn independently from the uniform distribution on $[0,1]$.

## Main results

**Optimal auction.** I construct a multidimensional analogue of Myerson's auction that maximizes expected revenue under Bayesian incentive compatibility (BIC) and interim individual rationality. Each buyer's full bid vector determines a score for each good. When the highest score is positive, the seller awards the good to a top scorer, breaking ties by lottery. I give finite sums that approximate the scores uniformly over all bids. Truthful buyers never pay more than the value of what they receive.

**Exclusion.** In every optimal BIC auction, exactly $1/(d+1)$ of each buyer's types have no chance of winning any good. With two goods, this fraction is one third, regardless of the number of buyers.

**Revenue.** Under the same interim participation constraint, requiring dominant-strategy incentive compatibility (DSIC) strictly lowers the supremum of expected revenue. Selling the goods separately in second-price auctions with a reserve of $1/2$ yields even less.

$$
R_{\mathrm{BIC}} > R_{\mathrm{DSIC}} > R_{\mathrm{Separate}}.
$$

**Why the gap arises.** Every optimal BIC auction exhibits a reversal that DSIC rules out. Holding rivals' bids fixed, a buyer can go from winning just one good to winning nothing by bidding more for that good and less for the others.

**Competition.** For fixed $d$, the revenue gap between BIC and DSIC is at most $d/(n+1)$ and vanishes as $n$ grows. Yet in every optimal BIC auction, the worst-case gain from deviating after seeing rivals' bids stays bounded away from zero. With two goods, the lower bound is $\sqrt{2}/6$ and doubles to $\sqrt{2}/3$ under ex post individual rationality.
