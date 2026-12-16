This page lists every named design pattern used in TransitSync code, where it is used and why it was chosen. The pattern is also named in the code's docstring

## Decision engine

### Strategy: control strategies (`DecisionController`)
- **Where:** [`simulator/control/interface.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/control/interface.py), class `DecisionController`
- **Problem:** the simulator must compare several holding rules (no control, schedule-based holding, headway regulation, connection protection) on the same scenario, and swap between them without changing simulator code ([#37](https://github.com/team-exception-handlers/TransitSync/issues/37))
- **How it is applied:** every holding rule is a subclass of `DecisionController` and implements one method, `evaluate(observation)`, which returns a tuple of `HoldAction` requests (empty for "do not hold"). The simulator only ever calls that method, so it does not know which rule it is running. The observation types (`ObservationSnapshot`, `TrainState`, `PlatformState`, `IncomingTransfer`) are frozen Value Objects, so a strategy cannot change simulator state through them
- **Why this pattern:** an `if strategy == ...` chain in the train logic would grow with every new strategy, mix decision rules with train movement, and let strategies reach simulator internals. Plain functions were also considered, but a class gives each strategy a `name` for selection in a scenario and a place for its own settings (for example the target headway). An abstract base class was chosen over a `Protocol` so that a strategy missing `evaluate` fails as soon as it is created
- **Added in:** [#147](https://github.com/team-exception-handlers/TransitSync/pull/147)

### Registry and Factory: selecting a strategy by name (`StrategyRegistry`)
- **Where:** [`simulator/control/registry.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/control/registry.py), class `StrategyRegistry`; the built-in list is `STRATEGIES` in [`simulator/control/strategies/__init__.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/control/strategies/__init__.py)
- **Problem:** a scenario file names its strategy as text (`"control": {"strategy": "no_control"}`), and the simulator has to turn that text into a strategy object without knowing every strategy class, failing clearly on a typo ([#49](https://github.com/team-exception-handlers/TransitSync/issues/49), [#45](https://github.com/team-exception-handlers/TransitSync/issues/45))
- **How it is applied:** `StrategyRegistry` is a lookup table from each strategy's `name` to its class. It checks every class when the table is built (it must be a concrete `DecisionController` with a unique, non-empty name). `build(name)` is the Factory method: it creates a fresh instance, or raises `UnknownStrategyError` listing the valid names. Scenario loading uses the same table, so an unknown name is rejected before the run starts, and `manifest.json` records which strategy ran
- **Why this pattern:** an `if name == ...` chain would need editing in several places for every new strategy. Registering each class with a decorator in its own module was also considered, but then a strategy is only available if something happens to import its module, which can fail silently. One explicit tuple keeps the list in one place, and adding a strategy is a one-line change
- **Table-driven builders (added later):** strategies that need settings (adaptive, connection protection, headway regulation, rolling horizon) are built through `_builders()`, a table pairing each strategy class with a small builder function that checks only that strategy's inputs. It replaced one `build` method with an `if issubclass(...)` chain for every strategy, which SonarQube flagged at cognitive complexity 27. Adding a strategy with settings now means one builder and one table row
- **Added in:** [#148](https://github.com/team-exception-handlers/TransitSync/pull/148); table-driven builders in the Release 1 SonarQube refactoring PR

### Null Object: the no-control baseline (`NoControlStrategy`)
- **Where:** [`simulator/control/strategies/no_control.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/control/strategies/no_control.py), class `NoControlStrategy`
- **Problem:** runs with no holding (the baseline every strategy is compared to) must go through the same decision code as runs with holding, so the comparison is fair ([#46](https://github.com/team-exception-handlers/TransitSync/issues/46))
- **How it is applied:** `NoControlStrategy` is a real strategy whose `evaluate` always returns an empty tuple. The simulator always has a strategy to ask, and it is the default when a scenario names none
- **Why this pattern:** using `None` for "no strategy" would need an `if strategy is None` check at every decision point and a second code path that the baseline alone would use. A baseline running different code from the strategies it is compared to could make them look better or worse for reasons unrelated to holding
- **Added in:** [#148](https://github.com/team-exception-handlers/TransitSync/pull/148)

### Strategy: schedule-based holding (`ScheduleBasedHoldingStrategy`)

- **Where:** [`simulator/control/strategies/schedule_based_holding.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/control/strategies/schedule_based_holding.py), class `ScheduleBasedHoldingStrategy`
- **Problem:** early trains need to wait until their scheduled departure, while on-time and late trains need no extra hold ([#47](https://github.com/team-exception-handlers/TransitSync/issues/47))
- **How it is applied:** the strategy compares the decision time with the current stop's scheduled departure in the immutable observation. It returns one `HoldAction` for the remaining seconds when early, or an empty tuple otherwise. Passenger loads and incoming transfers do not affect the decision
- **Why this pattern:** the existing `DecisionController` interface keeps the timetable rule separate from train movement and operating constraints. Both schedule-based holding and no-control use the same decision pipeline
- **Added in:** [#162](https://github.com/team-exception-handlers/TransitSync/pull/162)

## Station playback

### Observer: shared playback clock (`startPlaybackClock`)

- **Where:** [`web/src/lib/playback-clock.ts`](https://github.com/team-exception-handlers/TransitSync/blob/51d9ea40360d2a5b37d68d0d453dc9266bd2be98/web/src/lib/playback-clock.ts), function `startPlaybackClock`
- **Problem:** playback controls and station views must share a responsive clock without concurrent timers ([#83](https://github.com/team-exception-handlers/TransitSync/issues/83), [#87](https://github.com/team-exception-handlers/TransitSync/issues/87))
- **How it is applied:** one Zustand subscription observes playback state and requests at most one animation frame. Mounted views share that subscription through leases; only the last cleanup stops the clock. The store owns playback position, playing state and speed transitions, while views subscribe to the values they display
- **Why this pattern:** per-button or per-view timers can diverge and duplicate during React StrictMode remounts. One frame driver follows browser rendering while keeping timing calculations and transitions in the authoritative store
- **Introduced by:** [#166](https://github.com/team-exception-handlers/TransitSync/pull/166) (under review)
- **Extended for connection outcomes** — [`PassengerMetricsPanel`](https://github.com/team-exception-handlers/TransitSync/blob/c137ba52a70040c81090507c8bb0a10a20ef5813/web/src/components/passenger-metrics-panel.tsx) subscribes to the totals at the shared playback position in Results and both Compare scenarios. The subscription reuses the current totals between passenger events. Playback and backward seeks use the same clock and calculation. ([#270](https://github.com/team-exception-handlers/TransitSync/issues/270), [#271](https://github.com/team-exception-handlers/TransitSync/issues/271))

### Adapter: mapped connection fixtures (`buildMockRun`)

- **Where:** [`web/src/data/connection-runs.ts`](https://github.com/team-exception-handlers/TransitSync/blob/51d9ea40360d2a5b37d68d0d453dc9266bd2be98/web/src/data/connection-runs.ts), function `buildMockRun`, composing the existing `buildStationViewData` adapter
- **Problem:** the selector needs three documented connection identities while the frontend foundation supplies a playback fixture only for McGill ([#76](https://github.com/team-exception-handlers/TransitSync/issues/76))
- **How it is applied:** reuse the synthetic geometry and passenger pulse, remap station, platform, corridor and connection references to the saved backend mapping, then validate each resulting run. The UI labels these datasets as mock playback
- **Why this pattern:** copying JSON fixtures would duplicate geometry and make references harder to keep consistent. Adapting the established fixture preserves its tested playback contract and actual platform metadata without introducing a second data model. Real station geometry and a simulator-output adapter remain separate integration work
- **Introduced by:** [#166](https://github.com/team-exception-handlers/TransitSync/pull/166) (under review)

### Lookup table: passenger tracks by 5-minute window (`tracksNear`)

- **Where:** [`web/src/lib/get-network-snapshot.ts`](https://github.com/team-exception-handlers/TransitSync/blob/main/web/src/lib/get-network-snapshot.ts), function `tracksNear`, read by `getNetworkSnapshot`
- **Problem:** a full-day run has about 20 times the passenger tracks of a one-hour run, and the station view placed every track of the day on every animation frame ([#451](https://github.com/team-exception-handlers/TransitSync/issues/451))
- **How it is applied:** the first time a run is drawn, each track is filed under every 5-minute window it can be on screen in, from its first sample to boarding (or the end of the run). A frame looks up its own window and only places those tracks. The table is kept in a `WeakMap` keyed by the run, so a replaced run's table is freed with it
- **Why this pattern:** scanning all tracks costs the same at 01:00 as at 07:00, and grows with the length of the run. Sorting by start time alone would still have to scan everyone who started earlier and is still waiting. A window table gives each frame only the passengers that can be visible, and tests check the late-day snapshot matches the morning one
- **Added in:** [#507](https://github.com/team-exception-handlers/TransitSync/pull/507)

AI contribution for the station-playback documentation: 50% or more AI-generated

## Scenario parameters

### Lookup table: parameter ranges (`PARAMETER_RANGES`)

- **Where:** [`simulator/scenario_parameters.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/scenario_parameters.py), constant `PARAMETER_RANGES`, read by `parse_scenario_parameters` and by `_parameter_field` in [`api/simulation_run.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/api/simulation_run.py)
- **Problem:** transfer volume, train frequency, onboard load, walking time and maximum hold need one valid range each, checked the same way in scenario files, presets and the run endpoint ([#258](https://github.com/team-exception-handlers/TransitSync/issues/258), [#256](https://github.com/team-exception-handlers/TransitSync/issues/256))
- **How it is applied:** one table maps each parameter name to its minimum, maximum and step. The scenario loader checks values against it and names the field in its error; the Pydantic request model builds its `ge`, `le` and `multiple_of` limits from the same rows. The web sliders copy the numbers, and a pytest reads `web/src/lib/run-settings.ts` and fails if they drift
- **Why this pattern:** writing the limits inline in each validator would repeat every number in three places (loader, request model, front end), which is how the old `max_hold_time` limits ended up copied by hand. A table also lets the drift test loop over every parameter
- **Added in:** [#424](https://github.com/team-exception-handlers/TransitSync/pull/424) (table and scenario loader), used by the run request in [#422](https://github.com/team-exception-handlers/TransitSync/pull/422)

### Prototype: re-timed connecting line (`retime_line`)

- **Where:** [`simulator/trains/frequency.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/trains/frequency.py), function `retime_line`
- **Problem:** a user-chosen train frequency must give the connecting platform an exact headway, even when that needs more or fewer trains than the GTFS timetable has in the hour ([#259](https://github.com/team-exception-handlers/TransitSync/issues/259))
- **How it is applied:** the first train to leave the connecting platform is the prototype. Copy k is that train with every stop moved k headways later, keeping its capacity, line, run times and onboard load, with the ID `<id>:h<k>`
- **Why this pattern:** shifting the existing trips cannot add trains for a shorter headway, and building trains from scratch would need run times the network file does not give separately. Copying one real trip keeps its run times and only changes the spacing
- **Added in:** [#422](https://github.com/team-exception-handlers/TransitSync/pull/422)

AI contribution for the scenario-parameter documentation: 50% or more AI-generated

## Replication comparison

### Facade: paired comparison (`run_paired_comparison`)

- **Where:** [`api/paired_comparison.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/api/paired_comparison.py), function `run_paired_comparison`, called by `POST /simulation/paired-comparison` in [`api/replication_routes.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/api/replication_routes.py)
- **Problem:** one request has to run several holding and no-holding pairs, compute the paired difference, and work out each strategy's time to depart overall and per 5-minute bucket, with confidence intervals ([#280](https://github.com/team-exception-handlers/TransitSync/issues/280)). Time to depart is the seconds from getting off the first train to leaving on the connecting train
- **How it is applied:** the route makes one call. The function runs the pairs (`run_replication_pairs`), builds the paired-difference statistics (`replication_comparison`) and each strategy's results (`strategy_results`), and returns one `PairedComparisonResponse`. The route only handles the run limits and HTTP errors
- **Why this pattern:** putting these steps in the route would mix statistics with HTTP handling, and testing them would need a web request. The existing `/simulation/replication-comparison` route uses the same two replication functions, so both routes report the same paired difference for the same request
- **Added in:** [#539](https://github.com/team-exception-handlers/TransitSync/pull/539) (statistics) and [#541](https://github.com/team-exception-handlers/TransitSync/pull/541) (Facade and endpoint)

### Adapter: paired comparison response (`paired-comparison.ts`)

- **Where:** [`web/src/lib/paired-comparison.ts`](https://github.com/team-exception-handlers/TransitSync/blob/main/web/src/lib/paired-comparison.ts)
- **Problem:** the response of `POST /simulation/paired-comparison` is not in the shape the Compare chart and difference panel need ([#276](https://github.com/team-exception-handlers/TransitSync/issues/276))
- **How it is applied:** it checks the response, then converts it into chart points and the overall difference, each with its confidence range
- **Why this pattern:** if the API response changes, only this file has to change. Reading the response in each component would repeat the checks
- **Added in:** [#548](https://github.com/team-exception-handlers/TransitSync/pull/548), extended in [#550](https://github.com/team-exception-handlers/TransitSync/pull/550)

AI contribution for the replication-comparison documentation: 50% or more AI-generated
