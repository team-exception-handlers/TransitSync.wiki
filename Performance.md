## Performance

This page gives the performance targets, the expected size of the work, the measured results, where the time goes, what the design already does about it, and the plan if a target is still missed. All times are wall-clock seconds measured at the API. A browser adds network and drawing time on top.

### Expected scale

TransitSync is a decision-support tool for a few transit planners at a time, not a public app. What matters is the size of one simulation, not the number of users.

| Quantity | One-hour run (default) | Full-day run (US-8.1) |
|---|---|---|
| Simulated window | 07:00 to 08:00 (3,600 s) | 05:30 to 02:00 the next day (73,800 s) |
| Trains at the connection's two platforms | 36 | 458 |
| Transferring passengers | 977 | 17,715 |
| Passenger position samples sent for playback | 7,978 | 150,448 |
| Simulation events processed (arrivals, departures, boarding, walking, decisions) | 4,876 | 85,612 |
| API response | 1.2 MB | 22.6 MB |
| Peak memory of the API process | about 160 MB | about 490 MB |

*Transferring passengers* are the people walking between the REM and the Metro at the interchange; everyone else on board is only counted. A *decision* is the moment a train is ready to leave an interchange platform and the strategy decides whether to hold it.

The figures are for the McGill demo connection (No holding) on the busiest day in the data, Monday 2026-10-05. Behind the station view, the simulator runs every train of that day that visits one of the three interchanges, not only the trains of the selected connection: 1,783 trips and 2,663 interchange visits. The Saturday has 1,193 trips and the Sunday 1,129 ([reference network report](https://github.com/team-exception-handlers/TransitSync/blob/main/config/reference_network/report.md)).

**Replications.** The station view uses one run. The Compare screen uses one run per side, and can also show the average of 10 runs per side when the user asks for it. The replication comparison (US-6.2) repeats both sides with new seeds: a pilot of 5 replications (Édouard-Montpetit, Connection protection) gave a standard deviation of 2.345 s for the paired difference, so detecting a 2 s difference with 80% power needs **R = 11** replications, that is 22 one-hour runs per comparison ([#439](https://github.com/team-exception-handlers/TransitSync/issues/439), [Mathematical Foundations, section 10](Mathematical-Foundations#10-confidence-intervals-and-replication-count)).

The event and sample counts were measured on 13 Dec 2026 on main (`a77d08d`), McGill, No holding, seed 42; the other figures on 10 Dec.

Limits in the API that bound the work (see [Security](Security)):
- At most 4 runs at once, 30 run requests per minute for each client, and 120 s for each request (HTTP 503, 429 and 504 when exceeded). The two runs of a comparison share one 120 s limit
- At most 50 replications, and no replication request may simulate more than 100 hours in total, counting both runs of every replication. A larger request is rejected with HTTP 422 before any run starts ([#541](https://github.com/team-exception-handlers/TransitSync/pull/541)). This allows 50 one-hour replications or 2 full-day ones. A request under the cap can still reach the 120 s limit and return HTTP 504 ([#546](https://github.com/team-exception-handlers/TransitSync/issues/546))
- After every start, the API runs 21 one-hour sensitivity runs in the background: 3 connections, 7 runs each ([#514](https://github.com/team-exception-handlers/TransitSync/pull/514)). The benchmark and the CI speed check start the app without them (see [Fixed: startup sensitivity runs in the benchmark](#fixed-startup-sensitivity-runs-in-the-benchmark))

### Targets and measured results

Measured on 10 Dec 2026 on main (`4851051`) with the repo's benchmark function (`measure` in [`scripts/benchmark_simulation.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/scripts/benchmark_simulation.py)). Each request ran in a fresh process, so no cached run was reused. McGill connection, seed 42. Machine: a laptop with an Intel Core i7-1255U (10 cores, 15 W), 16 GB of memory, Windows 11, Python 3.12.1, NumPy 2.5.4 and Numba 0.68.1. The startup sensitivity runs were switched off by hand inside the measuring process, because otherwise they run during the timed request. The benchmark now leaves them out itself (see [Fixed: startup sensitivity runs in the benchmark](#fixed-startup-sensitivity-runs-in-the-benchmark)).

"Five strategies" means No holding, Schedule-based, Headway regulation, Connection protection and Adaptive. Coordinated (rolling horizon) is listed on its own.

| Operation | Target | How it is measured | Five strategies | Coordinated | Met |
|---|---|---|---|---|---|
| Start a simulation | Response within 2 s | `POST /simulation/run`, one hour | 2.50 to 2.57 s; Adaptive 4.27 s | Over 120 s, stopped with HTTP 504 | No |
| Change a parameter | Within 1 s | The same run again with the hold limit changed from 300 to 120 s. Nothing is reused, so it is a new run | 2.57 to 3.41 s | Over 120 s | No |
| Show results after the run | Within 2 s | From the end of the simulation to the last byte of the response, one hour | 0.09 to 0.38 s | | Yes |
| Compare holding with no holding | Within 2 s | `POST /simulation/passenger-comparison`: both runs and the passenger matching | 2.93 to 10.25 s | Over 120 s | No |
| Full-day run | Within 30 s | `POST /simulation/run` from midnight to the last train of the day (92,576 s), as in `test_full_day` | 65.9 to 89.5 s (No holding 66.9, Schedule-based 71.3, Headway regulation 80.2, Connection protection 65.9, Adaptive 89.5) | Over 120 s | No |
| Full-day results | Within 2 s | As "Show results", for the full-day run | 3.38 to 3.79 s | | No |
| Introduce train delays | Within 2 s | A delay preset is part of the run settings, so applying one starts a new run | Same as "Start a simulation" | | No |
| Process passenger transfers | No visible pause in playback | The API works out every transfer before playback starts, so playback only reads them | Not measured in the browser yet | | |
| Playback | About 30 frames per second | Browser | Not measured yet | | |
| Play, pause, rewind and speed controls | Within 500 ms | Browser | Not measured yet | | |

The real US-8.1 request (`run_length: full_day`, 05:30 to 02:00) returned HTTP 200 in 67.4 s for No holding and in 41.6 s for Connection protection (34 holds in the day). A single full-day run of the five strategies therefore fits inside the 120 s request limit on this laptop, but misses the 30 s target. The spread between those two requests also shows that a single long run on a laptop is a rough measure.

A full-day comparison does not fit. For the [Economic Impact](Economic-Impact) figures, Connection protection was compared with No holding over the same 05:30 to 02:00 window at each interchange, by calling the comparison directly without the API limits: 138 to 143 s for both runs and the passenger matching. The Compare screen sends the same settings to `POST /simulation/comparison`, where both runs share one 120 s limit. Sent through the API right after startup (McGill, Connection protection, full day), the request was stopped after 124 s with HTTP 504 and "The simulation took longer than 120 s and was stopped." This is covered by [#414](https://github.com/team-exception-handlers/TransitSync/issues/414): once a full-day run takes 30 s or less, both runs fit. Until then, a full-day comparison has to be shown on a faster machine, or with `TRANSITSYNC_RUN_TIMEOUT_S` raised on the demo machine.

The same code on Derick's machine ([#515](https://github.com/team-exception-handlers/TransitSync/pull/515), Python 3.13, idle) gave 2.45 to 2.54 s for one hour, which matches the laptop, but 31.8 to 32.8 s for a full day, about half the laptop's time. Long runs depend on the machine much more than short ones, so the full-day numbers have to be measured again on the demo machine, which is the one that counts for the targets.

The browser targets (playback, controls) are not measured yet. The plan is to record the frame rate with the browser's performance tools during a full-day playback, the heaviest case, and to add a Playwright check once end-to-end tests exist (see [Testing Plan](Testing-Plan-and-Continuous-Integration)).

### Where the time goes

From the profile in [#515](https://github.com/team-exception-handlers/TransitSync/pull/515) (cProfile of a full-day No holding run, by Derick):
- The simulation itself (`run_scenario`) is 95% of the request. Building and sending the response is small
- The largest single cost is the prediction-error draws. At every decision, the error model draws a load error and an arrival error for each of about 1,780 trains. That is 7.4 million keyed draws in a day, at about 1.2 µs each. A *keyed draw* is a random number computed from a hash of the seed and the train, so the paired holding and no-holding runs see the same errors
- The event log (about 1.4 s) and the passenger tracks (about 1.1 s) are small

At every decision, Coordinated searches combinations of holds over the train's next stations in a forward window, scores each combination with the break-even objective including downstream costs, and applies only the hold for the current station. One hour takes about 9 to 10 minutes (measured for [#490](https://github.com/team-exception-handlers/TransitSync/pull/490)), so the API stops it at 120 s. [#413](https://github.com/team-exception-handlers/TransitSync/issues/413) is open to speed it up.

Full-day responses are large: 22.6 MB for the real request, mostly passenger tracks (150,448 position samples for 17,715 passengers). The browser has to download and parse all of it before playback starts.

### What the design already does

| Technique | Where | What it saves |
|---|---|---|
| Run cache: the 8 most recent runs stay in memory, oldest dropped first | `MAX_CACHED_RUNS` in [`api/simulation_run.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/api/simulation_run.py) ([#410](https://github.com/team-exception-handlers/TransitSync/pull/410)) | Results, export and the compare screen read a finished run instead of running it again |
| Replication runs skip the cache | `run_without_cache` in `api/simulation_run.py` ([#440](https://github.com/team-exception-handlers/TransitSync/pull/440)) | Replications cannot push a run the user still has open out of the cache |
| Compiled train estimates | `train_values` in [`simulator/control/compiled_prediction.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/control/compiled_prediction.py), compiled with Numba ([#430](https://github.com/team-exception-handlers/TransitSync/pull/430)) | Each decision's estimates for all trains come from one compiled call instead of a Python loop. The kernel is compiled when the API starts (`warmup()`) and when the Docker image is built, so the first request does not wait |
| Keyed draws bound once per decision | [#421](https://github.com/team-exception-handlers/TransitSync/pull/421) | The part of the hash shared by every train in a decision is computed once |
| Prepared projections and downstream costs | `simulator/control/rolling_horizon.py`, `simulator/control/downstream.py` ([#429](https://github.com/team-exception-handlers/TransitSync/pull/429)) | Values that do not change within one decision are computed once, not once per candidate plan |
| Decision audit moved to disk past 8 MiB | `EstimateStore` in [`simulator/control/estimate_store.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/control/estimate_store.py) ([#420](https://github.com/team-exception-handlers/TransitSync/pull/420), [#427](https://github.com/team-exception-handlers/TransitSync/pull/427)) | A full-day audit does not have to fit in memory; playback keeps only the small part it shows |
| Playback window index | `tracksNear` in [`web/src/lib/get-network-snapshot.ts`](https://github.com/team-exception-handlers/TransitSync/blob/main/web/src/lib/get-network-snapshot.ts) ([#507](https://github.com/team-exception-handlers/TransitSync/pull/507)) | Each frame only places the passengers of its 5-minute window instead of scanning every track |
| Run limits | [`api/run_limits.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/api/run_limits.py) ([#490](https://github.com/team-exception-handlers/TransitSync/pull/490)) | One slow run cannot take over the server: 4 slots, a rate limit and a 120 s deadline |
| Opt-in performance tests and benchmark | [`tests/performance/`](https://github.com/team-exception-handlers/TransitSync/tree/main/tests/performance), `scripts/benchmark_simulation.py` ([#416](https://github.com/team-exception-handlers/TransitSync/pull/416)) | Every target can be measured again in one command, in fresh processes, without slowing CI |

Open: [#515](https://github.com/team-exception-handlers/TransitSync/pull/515) compiles the keyed draws for full-day runs ([#414](https://github.com/team-exception-handlers/TransitSync/issues/414)). On Derick's machine it takes the five strategies from about 32 s to about 28 s for a full day, with byte-identical output.

### Plan if a target is still missed

In order, cheapest first:
1. Merge [#515](https://github.com/team-exception-handlers/TransitSync/pull/515), then measure again on the demo machine
2. Coordinated ([#413](https://github.com/team-exception-handlers/TransitSync/issues/413)): compile the candidate search with Numba like the train estimates, or limit how many future visits a plan looks at. Until then, a Coordinated run stops at 120 s with a clear message in the app
3. Less work per decision: the error model estimates every train of the day at every decision. Estimating only the trains that can reach the interchange within the decision's horizon would stop that cost from growing with the length of the run. This changes the audit records, so it needs a team decision and new reference captures
4. Background work off the request path: run the startup sensitivity runs and the replications in separate worker processes (Python's `multiprocessing`, already in the stack), so they do not share the interpreter with user requests, or compute the sensitivity results once when the image is built
5. Smaller full-day responses: compress the JSON (FastAPI's `GZipMiddleware`) and send passenger tracks one time window at a time
6. Last resort: move the event loop and the estimates to a compiled language (Rust with PyO3, or C++ with pybind11) behind the same Python API. Not planned: the determinism and reference tests would have to be ported, and Numba already compiles the hottest loop

The 1 s parameter-change target can only be met if a one-hour run takes under 1 s, because every change is a new run. The options are to start the run as soon as a setting changes instead of waiting for Run, or to agree on a new target with the stakeholder.

### Fixed: startup sensitivity runs in the benchmark

Since [#514](https://github.com/team-exception-handlers/TransitSync/pull/514) (US-9.1), every API start runs the sensitivity analysis for all 3 connections in a background thread: 21 one-hour runs, about a minute on the laptop. The benchmark started the app the normal way, so those runs went on during the timed request:
- The first one-hour run after startup took 5.0 s instead of about 2.5 s. Both share one Python interpreter, and only one thread runs Python code at a time
- The benchmark recorded 22 simulation runs for one request, so its `simulation_s` (61.3 s) and `results_s` (-54.3 s) were wrong. Its full-day scenario change also applied to the background runs

Fixed for [#525](https://github.com/team-exception-handlers/TransitSync/issues/525): `measure()` now starts the app without its startup work (`_client_without_background_work` in [`scripts/benchmark_simulation.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/scripts/benchmark_simulation.py)) and stops the comparison worker pool itself. [`tests/scripts/test_benchmark_isolation.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/tests/scripts/test_benchmark_isolation.py) runs real measurements and fails if a request counts any simulation but its own (it counted 22 and 23 before the fix) or if `results_s` is negative. The timings on this page were taken with the runs switched off by hand, so they are unchanged.

The API itself still does this work at every start, so a planner's first run in the first minute is slower. That is a product decision, not a benchmark problem.

### Checks in CI

- **On every pull request** (blocking): [`tests/api/test_run_speed.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/tests/api/test_run_speed.py) runs the one-hour No holding run three times in the normal `pytest` job and fails if the fastest is over 9 s. The budget is about twice the run's time under `pytest --cov` (3.9 to 4.8 s per run on GitHub's runner, 4.2 to 4.7 s on a 2-core Linux machine), so only a real slowdown fails it, not run-to-run noise. The fastest time is shown in the job summary of every run. Tested by adding a 6 s pause to the run, which made the check fail
- **Every Monday, or by hand** (not blocking): the [Performance targets](https://github.com/team-exception-handlers/TransitSync/actions/workflows/performance.yml) workflow runs every target on this page (`pytest -m performance`) on a GitHub runner and puts the results table in the job summary. A missed target shows as a warning, so the run stays useful while targets are still open; the job only fails if the suite itself breaks. To run it now: Actions, Performance targets, Run workflow

The 30 s full-day target is not a blocking check, because it is not met yet and would fail every pull request. It is tracked by the weekly run instead.

### How to measure again

```
.\.venv\Scripts\python.exe -m pytest tests/performance -m performance -s              # every target
.\.venv\Scripts\python.exe -m pytest tests/performance -m performance -s -k full_day   # full day only
.\.venv\Scripts\python.exe -m scripts.benchmark_simulation --strategy no_control --full-day --repeats 3 --output .benchmarks/no-control-full-day
```

`.benchmarks/` is git-ignored.

AI acknowledgement: drafted with Claude, reviewed and edited by Priyesh
