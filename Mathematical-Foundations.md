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

---

## 2. Pulsed arrival model

**Concept:** Non-homogeneous point process

### The observation

Transferring passengers do not arrive at a steady rate. A REM train arrives, and over the next few minutes a crowd emerges from the corridor: fast walkers first, then the bulk of the group, then a thinning tail. 

Arrivals occur in waves tied to train events rather than as a continuous trickle.

### General form

A counting process $N(t)$ records how many events have occurred by time $t$. The rate at which they occur is called the intensity, written $\lambda$.

**Homogeneous** — the rate stays constant, so the expected count grows in a straight line:

$$E[N(t)] = \lambda t$$

**Non-homogeneous** — the rate changes over time, so the expected count is the rate accumulated over the interval:

$$E[N(t)] = \int_0^t \lambda(u)\, du$$

Transfer arrivals are the second kind. The rate jumps after each train arrival and falls to near zero in between.

### Why the homogeneous case fails

Under a constant rate $\lambda$, the number of passengers caught by a hold of $h$ seconds is rate times duration:

$$N(h) = \lambda h$$

Substituting into the break-even condition from section 1:

$$\lambda h \cdot H \cdot w_{\text{wait}} > L \cdot h \cdot w_{\text{onboard}}$$

$$\lambda H \cdot w_{\text{wait}} > L \cdot w_{\text{onboard}}$$

The hold duration cancels out. The condition no longer depends on $h$, so there is no best duration to find: the model allows only an indefinite hold or none at all.

Since $\lambda$ is small for a dispersed stream of arrivals while $L$ is comparatively large, the inequality is rarely satisfied. A constant-rate model therefore returns a negative result at every station, every time of day, and under every parameter setting.

### Our form

Arrivals are driven by train events rather than by the clock. Each train releases a group of size $M$ whose walking times follow a distribution $F$. The number who have reached the platform by time $h$ is the group size multiplied by the fraction who have finished the walk:

$$N(h) = M \cdot F(h + s)$$

| Symbol | Meaning |
|---|---|
| $M$ | size of the transferring group released by one train |
| $F$ | cumulative distribution of walking times, estimated from field measurement |
| $h$ | hold duration under consideration |
| $s$ | slack available before the scheduled departure |

The term $s$ excludes passengers who would have made the connection without any hold, so $N(h)$ counts only the additional passengers the hold brings in.

### Where F comes from

$F$ is the only term in this formula that we measure directly. $M$ is treated as a swept parameter, since transfer volumes are not published, and $s$ follows from the simulated schedule.

The field sessions exist to estimate $F$. At each interchange, arrivals onto the connecting platform are counted in 15-second blocks for six minutes after each train arrival. Repeated across roughly ten trains per session and across time bands, this produces the empirical shape of the walk, from which a continuous distribution is fitted by maximum likelihood (section 3).

Until those measurements are complete, the simulation runs on a placeholder distribution, labelled as assumed in the parameter provenance system. Replacing it is a configuration change rather than a code change.

### Why this formulation admits an optimum

$F$ is a cumulative distribution, so $N(h)$ follows an S-shaped curve: it rises steeply through the middle of the walking-time range, then levels off once most of the group has arrived.

This means each additional second of holding catches fewer passengers than the second before, while the cost continues to grow at a steady rate, since every onboard passenger absorbs the full delay. A benefit that levels off against a cost that keeps rising produces a clear maximum, and that maximum is the optimal hold duration.

The position of that maximum is determined by the shape of $F$, which is why the field measurement is load-bearing rather than incidental. A narrow distribution, where the group arrives within a short window, produces a steep rise and early saturation, so holding catches few additional passengers. A wide distribution with a long tail rises gradually, and holding remains worthwhile for longer. The mean walking time could be estimated by walking the corridor a few times; the spread could not, and it is the spread that determines the result.

### Where we use it

Passenger generation in the simulation engine. Transferring passengers are created as a batch on each train arrival event and spread over time according to their sampled walking times.

A regression test asserts that arrivals remain non-uniform. A later simplification to a constant rate would run without error and return plausible values while removing the effect under study.