# Quantile pooling auditor

Paste raw latency samples from two or more shards and see how far the mean of the shard p95 values, and the traffic-weighted mean of the shard p95 values, land from the real pooled p95.

**Live demo:** https://0xelitesystem.github.io/quantile-pooling-auditor/

Averaging your shards' p95 values does not give you the fleet p95, and the standard fix for that, weighting each shard's p95 by its request count, can be much worse than the mistake it corrects. On a 90/10 split of two normal populations the plain mean of the shard p95s is off by roughly 36 percent while the traffic-weighted mean is off by roughly 78 percent, a ratio of roughly 2.2 to 1 in favour of the estimator everybody treats as naive.

## Use

1. Open the page. It loads already filled with a worked example, so the first thing you see is a live verdict rather than an empty box.
2. Replace the contents of each shard box with your own raw samples. Numbers can be separated by spaces, commas, semicolons, tabs or newlines. Negative and zero values are legal. You can also drop a plain text file onto a shard box.
3. Pick a quantile with the p field, or the p50 / p90 / p95 / p99 quick buttons. Set a unit label if you want the numbers to read as ms, s, or anything else.
4. Add more shards with the "Add a shard" button. Every shard you leave visible must hold samples, or the page refuses to compute and tells you which one is empty.
5. Read the signed errors. Every error carries an explicit plus or minus, and the word "overstates" or "understates" is chosen from the sign of that number at run time, never assumed.
6. Press "Run self test" to re-run the shipped fixtures in your own browser. It runs 94 assertions plus one positive control that is designed to fail. If the control ever reports a pass, the harness is broken and nothing above it should be trusted.

Quantiles use the type 7 definition, the default in NumPy's `percentile` and the same one Excel's `PERCENTILE.INC` uses. For a sorted sample of n values and p in [0, 1], h = (n - 1)p, lo = floor(h), and the answer is xs[lo] + (h - lo) x (xs[lo+1] - xs[lo]), with lo+1 clamped to the last index. Nothing is rounded and no other quantile type is offered.

## The worked example

The page loads with this example, and every number in it is checkable by hand from the type 7 definition above.

Shard A, edge cache, 18 samples in ms: `40 42 44 46 48 50 52 54 56 58 60 62 64 66 68 70 72 74`
Shard B, cold path, 2 samples in ms: `900 1000`

| Quantity | Value | Signed error vs pooled |
| --- | --- | --- |
| Shard A p95 | 72.30 ms | |
| Shard B p95 | 995.00 ms | |
| Spread of the shard p95 values | 922.70 ms | |
| Pooled p95, computed once on all 20 samples | 905.00 ms | the reference |
| Unweighted mean of the shard p95 values | 533.65 ms | -41.03 percent, understating |
| Traffic-weighted mean of the shard p95 values | 164.57 ms | -81.82 percent, understating |

The verdict line reads: the traffic-weighted correction is 1.99 times further from the truth than the unweighted mean it replaces. The arithmetic is short enough to check on paper. For n = 18, h = 17 x 0.95 = 16.15, so p95 = 72 + 0.15 x (74 - 72) = 72.30. For n = 2, h = 1 x 0.95 = 0.95, so p95 = 900 + 0.95 x (1000 - 900) = 995.00. For the pooled n = 20, h = 19 x 0.95 = 18.05, so p95 = 900 + 0.05 x (1000 - 900) = 905.00. The shipped self test asserts all six of those values.

### The sign flips, so the direction word is never hardcoded

Take shard A distributed N(100, 10) and shard B distributed N(1000, 100), and sweep the traffic share of the fast shard. The table below is analytic, not sampled. There is no seed and nothing here moves between runs: the shard p95 values come from the inverse normal CDF, and the pooled p95 is found by bisecting the mixture CDF w x F_A(x) + (1 - w) x F_B(x) at 0.95. Every row below was solved twice, once that way and once in the cancellation-free tail-balanced form (1 - w) x F_B(x) - w x (1 - F_A(x)) = 0.95 - w, and the two agree to within 3e-14.

The exact split w = 0.95 is deliberately not in the table. At w = p the equation collapses to a balance between two tails of order 1e-17, the fast shard's CDF has already rounded to exactly 1.0 in float64 across the whole plateau, and a direct bisection of the mixture CDF returns the point where that rounding happens rather than the root. That is a property of double precision, not of the estimators, so it is not a receipt worth publishing. The sign flip it would have illustrated is carried by the 97/3 and 99/1 rows, which reproduce exactly under both solvers.

Shard A p95 = 116.4485, shard B p95 = 1164.4854, so the unweighted mean of the shard p95 values is 640.4669 at every split. Only the pooled truth moves.

| Traffic split A/B | Pooled p95 | Unweighted mean | Error | Traffic-weighted mean | Error | Ratio of the two errors |
| --- | --- | --- | --- | --- | --- | --- |
| 50/50 | 1128.1552 | 640.4669 | -43.23 percent | 640.4669 | -43.23 percent | 1.000 |
| 90/10 | 1000.0000 | 640.4669 | -35.95 percent | 221.2522 | -77.87 percent | 2.166 |
| 97/3 | 120.4114 | 640.4669 | +431.90 percent | 147.8896 | +22.82 percent | 0.053 |
| 99/1 | 117.4602 | 640.4669 | +445.26 percent | 126.9289 | +8.06 percent | 0.018 |

The first two rows understate. The last two overstate, by a lot. The rule in plain words: when the fast shard's traffic share exceeds p, the pooled p-quantile falls back inside the fast shard, and every average of shard p-quantiles overstates. That is a strict inequality and the crossing is abrupt; at 94.9/5.1 both estimators still understate, at 95.1/4.9 both already overstate. Below the threshold the traffic-weighted estimator is the worse of the two across the whole band from 60/40 to 94/6, with the ratio rising monotonically through 1.221 at 60/40, 1.459 at 70/30, 1.736 at 80/20, 2.166 at 90/10, 2.343 at 92/8 and 2.755 at 94/6. Above it the ordering inverts. That is precisely why this page prints a signed number and picks its direction word at run time instead of shipping a fixed story about which estimator is optimistic.

A second hand-checkable receipt for the overstating regime, which the self test also asserts: shard A is 96 samples running 100.0, 100.5, 101.0 up to 147.5, shard B is 4000, 4200, 4400 and 4600, a 96/4 split. Pooled p95 is 147.0250 ms, the unweighted mean of the shard p95 values is 2357.5625 ms at +1503.51 percent, and the traffic-weighted mean is 322.1200 ms at +119.09 percent. Both overstate.

## When the naive answer is correct

The theorem, stated for the object it is actually true of: when all shard **population** quantiles are equal to x, the mean of those quantiles equals the pooled population quantile exactly, for any shard distribution shapes and any mixing weights, because if every component CDF equals p at x then every convex mixture of them equals p at x.

That argument is about CDF inverses. This page computes the finite-sample type 7 quantile, which is an interpolated order statistic, and the mixture identity does not carry over to it. Two shards can return a bit-identical p95 and still pool to a different one. Here is the smallest counterexample, at p = 0.9, hand-checkable from the type 7 definition above and asserted by the shipped self test:

Shard A: `0 1 3 3 4`, shard B: `2 2 3 3 4`. Each has n = 5, so h = 4 x 0.9 = 3.6 and each p90 is 3 + 0.6 x (4 - 3) = 3.60. The spread is exactly zero. The pooled sample is `0 1 2 2 3 3 3 3 4 4`, so h = 9 x 0.9 = 8.1 and the pooled p90 is 4 + 0.1 x (4 - 4) = 4.00. The mean of the shard p90 values is 3.60, which is -10.00 percent off.

So the spread the page prints, max minus min of the per-shard quantiles, is a useful hint about how close the shards are, and it is not a bound on the error. The signed error printed beside it is the measured answer, and that is the number to read.

There is no hypothesis test here, and that is deliberate.

A KS test is deliberately not used here; at n=10000 it rejects homogeneity on shards whose mean-of-p95 error is 0.02 percent.

What ships instead is the pair of quantities the tool already computes: the signed percentage error between the mean of the shard quantiles and the pooled quantile, captioned "the naive answer is fine here" when its absolute value is under 5 percent, and the spread of the per-shard quantiles. The signed error is the actual size of the mistake rather than a proxy for it, and the spread is the context for it.

The 5 percent band is scale free, so it is only applied when there is a percentage to apply it to. If the pooled quantile is exactly zero there is no percentage, only a raw difference in your unit, and the page says so and refuses to judge instead of captioning it "fine here". A difference of 4.75 is nothing in nanoseconds and a great deal in seconds, and the page has no way to know which you pasted.

## What this tool does not do

Prometheus already merges buckets across shards with histogram_quantile(0.9, sum by (le) (rate(http_request_duration_seconds_bucket[10m]))). Use that. This panel differs only in returning the bucket-bounded interval instead of Prometheus's linear-interpolation point, because Prometheus assumes a uniform distribution of observations inside the bucket. On Prometheus default buckets that interval can be far wider than the point estimate's error: for a 90/10 lognormal fleet the true pooled p95 is 1.2106 s, the point answer is 1.3683 s (+13.02 percent), and the honest interval is [1.000, 2.500] s, 9.5 times wider than that error.

The bucket panel was therefore cut, and this tool ships raw samples only: there is no histogram parser, no `le` label handling, no exposition-format tokeniser, and no second input mode of any kind. Those five figures are one sample, not a limit, so the generator and the draw order are part of the recipe and are stated exactly. Seed CPython's standard-library `random` at 7 with `random.seed(7)`, then draw 90000 fast-shard values with `random.lognormvariate(math.log(0.08), 0.6)` and then 10000 slow-shard values with `random.lognormvariate(math.log(1.2), 0.6)`, in that order. Bucket the pool into the client_golang default boundaries (0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10 seconds), then compare the type 7 quantile of the raw pool against the linear interpolation inside the bucket that first reaches 95 percent of the cumulative count. That is about thirty lines and it returns 1.2106, 1.3683, +13.02 percent, [1.000, 2.500] and 9.5 exactly. A different generator moves the figures: NumPy's `default_rng(7)` and `RandomState(7)` both give different numbers on the same recipe, so do not substitute one.

The PromQL expression above was checked character by character against https://prometheus.io/docs/prometheus/latest/querying/functions/, and the uniform-distribution statement is a paraphrase of the same page. This project is independent and unaffiliated with Prometheus, NumPy, Microsoft, or any observability vendor. No code from any of them is reproduced here; the type 7 quantile was reimplemented from its published definition.

There is also no distribution fit, no parameter estimate, no confidence interval, no bootstrap, no p-value, no chart library, and no "recommended estimator" badge. Two sentences stay visible on the page at all times to keep the scope honest: this fits no distribution and estimates no parameters, it sorts your numbers and reads off order statistics; and per-shard p95 values alone are not enough to recover the pooled p95, you need the samples.

## Why this exists

Tail latency is the one number an on-call rotation actually argues about, and the 95th percentile of a pooled request stream is not the average of the 95th percentiles of its parts. Every dashboard that shows a p95 per shard invites you to average them, and every review of that habit ends with somebody suggesting you weight by traffic instead. Both moves are wrong in the general case, and which one is more wrong depends on where the traffic sits relative to the quantile you asked for. The only way to know is to compute the pooled quantile on the actual samples and look at the signed difference, which is a five line calculation nobody bothers to do because it means pasting numbers somewhere.

So this is somewhere to paste them that does not upload them. One HTML file, no build step, no dependency, no analytics, no account, no network call. Open it from a `file://` URL on a laptop with the network off and it works identically. It is MIT licensed, so if it is useful you can vendor the single file into your own runbook and stop depending on this repository existing.

## Privacy

Everything runs in your browser. The page makes no network request of any kind: no CDN, no web font, no analytics, no beacon, no telemetry. It sets no cookie and writes nothing to storage. Your pasted samples never leave your machine, which is what makes it safe to paste production latency numbers into it.

## Run locally

    git clone https://github.com/0xelitesystem/quantile-pooling-auditor.git
    cd quantile-pooling-auditor

Then open `index.html` in any browser. There is no server requirement, so double clicking the file works. If you prefer to serve it:

    python -m http.server 8000

Then open http://localhost:8000/.

## Build

There is no build. `index.html` is one self-contained file with inline CSS and JavaScript, no dependencies and no toolchain. Edit it and reload.

## License

MIT. Copyright (c) 2026 RBL Industries LLC. See `LICENSE`.

## Related

- https://github.com/0xelitesystem/eval-significance-calculator
- https://github.com/0xelitesystem/embedding-similarity-calibrator
- https://github.com/0xelitesystem/logging-and-observability-basics-reference

## More

Part of a catalog of single-file browser tools and plain-language references, all MIT licensed and dependency-free: [0xelitesystem.github.io](https://0xelitesystem.github.io/). Built by [elitesystem.ai](https://elitesystem.ai).
