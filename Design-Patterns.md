# Design Patterns

This page lists every named design pattern used in TransitSync code, where it is used and why it was chosen. A design pattern is a well-known, reusable way of structuring code to solve a common problem. Each entry is added in the same pull request as the code that uses the pattern, and the pattern is also named in that code's docstring.

## Decision engine

### Strategy: control strategies (`DecisionController`)
- **Where:** [`simulator/control/interface.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/control/interface.py), class `DecisionController`
- **Problem:** the simulator must compare several holding rules (no control, schedule-based holding, headway regulation, connection protection) on the same scenario, and swap between them without changing simulator code ([#37](https://github.com/team-exception-handlers/TransitSync/issues/37))
- **How it is applied:** every holding rule is a subclass of `DecisionController` and implements one method, `evaluate(observation)`, which returns a tuple of `HoldAction` requests (empty for "do not hold"). The simulator only ever calls that method, so it does not know which rule it is running. The observation types (`ObservationSnapshot`, `TrainState`, `PlatformState`, `IncomingTransfer`) are frozen Value Objects, so a strategy cannot change simulator state through them
- **Why this pattern:** an `if strategy == ...` chain in the train logic would grow with every new strategy, mix decision rules with train movement, and let strategies reach simulator internals. Plain functions were also considered, but a class gives each strategy a `name` for selection in a scenario and a place for its own settings (for example the target headway). An abstract base class was chosen over a `Protocol` so that a strategy missing `evaluate` fails as soon as it is created
- **Added in:** pull request for [#37](https://github.com/team-exception-handlers/TransitSync/issues/37) (`feature/controller-interface`)
