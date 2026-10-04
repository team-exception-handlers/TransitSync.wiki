## 1. Break-even calculation

**Concept:** Cost-benefit comparison

Every holding decision is a trade. Waiting benefits the passengers who then make their connection, and costs everyone already on board. The decision is worthwhile only when the first outweighs the second.

Both sides are expressed in passenger-seconds, which makes them directly comparable: one person delayed sixty seconds is the same quantity as sixty people delayed one second.

### General form

A standard cost-benefit decision rule: act when the expected gain exceeds the expected loss.

$$\sum \text{benefit} > \sum \text{cost}$$

### Our form

$$\text{Benefit}(h) = N(h) \cdot H \cdot w_{\text{wait}}$$

$$\text{Cost}(h) = L \cdot h \cdot w_{\text{onboard}} + \text{downstream cost}$$

$$\text{Hold if } \text{Benefit}(h) > \text{Cost}(h)$$

| Symbol | Meaning |
|---|---|
| $h$ | hold duration in seconds |
| $N(h)$ | passengers who board because of the hold |
| $H$ | headway they would otherwise wait |
| $L$ | passengers already on board |
| $w$ | weighting of waiting time against onboard time |

### Where we use it

This is the core of the decision engine. It is implemented as a pure function with no dependency on simulator state, so it can be unit tested against values calculated by hand and explained independently in the final report.