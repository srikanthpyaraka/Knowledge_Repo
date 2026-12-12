---
title: "To Catch an Uplift: Measuring the Impact of Ads on Netflix | by Netflix Technology Blog | Dec, 2026 | Netflix TechBlog"
url: "https://medium.com/netflix-techblog/to-catch-an-uplift-measuring-the-impact-of-ads-on-netflix-b5f3e838b56d"
author: "Netflix Technology Blog"
published: "2026-12-08T18:21:13.047Z"
source_type: "medium"
captured: "2026-12-12"
signal_score: 92
verdict: "Direct"
stack: [MurmurHash3, Netflix Conversions API (CAPI), Netflix Pixel]
tags: [causal-inference, advertising-tech, experimentation, ghost-ads]
why_saved: ""
tokens_used: 0
asset_count: 6
---

## Core Claim
Netflix measures true ad exposure impact rather than ad eligibility by implementing a live-auction ghost ads framework. This infrastructure successfully prevents the focal ad from serving to control members after winning the auction, enabling unbiased causal inference for Brand Lift and Conversion Lift products.

## Architecture & Workflow Mechanics
1. Randomization: Assign treatment vs control dynamically as members arrive by hashing unique campaign ID and member ID using MurmurHash3.
2. Auction Evaluation: Allow ad opportunities for control members to enter the live auction, executing the same targeting, ranking, and bid evaluation steps as treatment members.
3. Enforcement: Withhold the focal ad at the very last step after bids are evaluated when a control flag is triggered, falling back to the runner-up bid.
4. Logging: Log a ghost impression at a moment designed to match regular ad serving logs, generating a control population running parallel to treated members.
5. Post-Processing & Reweighting: Address non-response bias in surveys via inverse propensity score weighting to yield robust causal lift estimates.

## Hard Evidence & Benchmarks
- The Netflix ads tier reaches over 250 million monthly active viewers worldwide as of mid-2026.
- Ghost ads infrastructure launched in Q4 2025.
- The large majority of lift experiments run to date have met the internal quality bar on all three cumulative monitoring metrics.

## Trade-Offs & Limitations
- Live-auction ghost ads require a heavier engineering lift and careful monitoring because they interact directly with real-time production delivery decisions.
- Simulated auction ghost ads avoid touching live production pipelines but suffer from measurement drift over time as simulations diverge from reality.
- Survey-based metrics require inverse propensity score reweighting to correct for non-response bias and accurately represent the broader ad-exposed population.

## Key Snippets, Commands & Tables
```
w(x) = P(T=1 | A=1, X=x) / P(T=1, S=1, R=1 | A=1, X=x)
```

## Visual References & Diagrams
![Figure 1: Treatment vs Control Allocations](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*X77zbtWJydcVUqDspsbmxg.png)
*Figure 1: Treatment vs Control Allocations*

![Figure 2: Finding a Comparable Control Group](https://miro.medium.com/v2/resize:fit:1400/1*E2ob2QP9sJ3EPb0pAXgrLA.png)
*Figure 2: Finding a Comparable Control Group*

![Figure 3: Ghost Ads Enforcement and Logging](https://miro.medium.com/v2/resize:fit:1400/1*xEzgyY_qKffr74jhLtHeXw.png)
*Figure 3: Ghost Ads Enforcement and Logging*

![Figure 4: Example of Monitoring SRM Components](https://miro.medium.com/v2/resize:fit:1400/1*AjQAD7uQ1ranKnfkb5J37g.png)
*Figure 4: Example of Monitoring SRM Components*

![Figure 5](https://miro.medium.com/v2/resize:fit:1400/1*qHQL0V817qUOKsj76_TlCA.png)
*Figure 5*

![Figure 5: Adjusting for the Composition of Survey Respondents](https://miro.medium.com/v2/resize:fit:1400/1*gJuJQn06e9BB809jzdV5CA.png)
*Figure 5: Adjusting for the Composition of Survey Respondents*

## Thread Counter-Arguments
- Placebo ads (like charity PSAs) can shift user mood or behavior, making them an inadequate counterfactual compared to true live-auction ghost ads.
- Filtering treated members to only those who saw the ad introduces severe selection bias because the control group lacks a corresponding filter.

## Actionable Takeaways
- [ ] Implement live-auction ghost ads instead of simulated auctions or placebo ads to capture the true counterfactual without model drift.
- [ ] Use cryptographic hashing (such as MurmurHash3 on campaign and member IDs) for stateless, consistent dynamic treatment allocation.
- [ ] Deploy rolling window metrics (like rpSRM) to detect upstream auction changes and system anomalies in real time before they invalidate ongoing experiments.

## Connected Concepts
[[MurmurHash3]] [[Netflix Conversions API (CAPI)]] [[Netflix Pixel]]
