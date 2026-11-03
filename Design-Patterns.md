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
- **Added in:** [#148](https://github.com/team-exception-handlers/TransitSync/pull/148)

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
