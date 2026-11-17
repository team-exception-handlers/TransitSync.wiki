# Core Flows

TransitSync is mostly its own logic, not calls to outside services: a discrete-event simulator, a decision engine that decides whether to hold a train, and a playback view that turns the simulator's output into an animation. This page lists those flows and links to the code. The maths behind them is on [[Mathematical Foundations]], and the patterns on [[Design Patterns]].

The only outside data is the public STM and REM GTFS feeds, which we load once into Supabase and convert into our own reference network file. Nothing calls an outside API while the app runs.

## 1. Deterministic discrete-event engine

A run is a list of timed events processed in order. Every component (trains, passengers, the decision engine) schedules its work on one shared clock.

- **Event queue and clock.** Events are ordered by time, then by a documented tie priority, then by the order they were scheduled, so two runs with the same seed process the same events in the same order. [`simulator/engine/event_queue.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/engine/event_queue.py), [`simulator/engine/events.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/engine/events.py)
- **Independent random streams.** Each source of randomness (demand, walking times, prediction error, and so on) has its own generator derived from the run's seed. [`simulator/engine/random_streams.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/engine/random_streams.py)
- **Runner.** Loads a scenario, starts the components, processes events until the end of the run, writes the event log, decision audit, summary and manifest, then checks passenger conservation and the operating rules over the whole run. A failed run leaves no partial output. [`simulator/engine/runner.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/engine/runner.py), [`simulator/control/validation.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/control/validation.py)

## 2. Building the network from GTFS

- **Extraction.** Scripts read the STM and REM GTFS feeds from Supabase for chosen service dates and write the platforms, lines and timetables for our three interchanges to a versioned JSON file. GTFS times past midnight (like `25:00`) are kept as seconds. [`scripts/extract_network.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/scripts/extract_network.py), [`scripts/gtfs_schedule.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/scripts/gtfs_schedule.py), [`config/reference_network/`](https://github.com/team-exception-handlers/TransitSync/tree/main/config/reference_network)
- **Network model.** Station complexes, line memberships, platforms and shared REM–Metro transfer corridors are built from that file and validated. [`simulator/network.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/network.py), [`simulator/timetable.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/timetable.py)

## 3. Trains

- **Train generation** from the published timetable or from fixed headways. [`simulator/trains/train_generator.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/trains/train_generator.py)
- **Movement and delay propagation.** Trains arrive, dwell and depart on a shared platform clock, a minimum gap is kept between trains on the same platform, and a late train delays the trains behind it. Holds from the decision engine are applied here. [`simulator/trains/train_component.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/trains/train_component.py)
- **Dwell time** grows with boarding and alighting volumes, with a crowding penalty as the train fills, and REM doors have a fixed boarding budget per stop. [`simulator/trains/dwell.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/trains/dwell.py), [`simulator/trains/door_throughput.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/trains/door_throughput.py)
- **Disruptions:** train delays, suspensions and dispatch irregularity. [`simulator/trains/disruption.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/trains/disruption.py), [`simulator/trains/suspension.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/trains/suspension.py), [`simulator/trains/spacing.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/trains/spacing.py)

## 4. Passengers

- **Demand and generation.** Demand changes by time of day. When a feeder train arrives, the number of transferring passengers is a Poisson draw from that demand, and each one gets a destination. [`simulator/passengers/demand.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/passengers/demand.py), [`simulator/passengers/generation.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/passengers/generation.py)
- **Walking.** Each passenger's walking time across the transfer is sampled from a right-skewed (exponential) distribution on its own random stream. [`simulator/engine/walking_sampler.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/engine/walking_sampler.py)
- **Corridor queueing.** A corridor lets a limited number of passengers through per minute, and the rest queue in arrival order. [`simulator/passengers/corridor.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/passengers/corridor.py), [`simulator/passengers/transfer_component.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/passengers/transfer_component.py)
- **Boarding and alighting.** Passengers wait in first-in, first-out platform queues, alight at their destination, and board until the train is full. Passengers who don't fit are left behind for the next train. [`simulator/passengers/platform_queue.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/passengers/platform_queue.py), [`simulator/trains/train.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/trains/train.py)

## 5. Decision engine: should this train wait?

Every time a train is about to leave an interchange, the decision engine decides whether to hold it for transferring passengers.

```mermaid
flowchart LR
    DUE["Train due to depart"] --> OBS["Observation builder<br/>true snapshot"]
    OBS --> ERR["Prediction error model<br/>estimates"]
    ERR --> STRAT["Strategy<br/>proposes a hold"]
    STRAT --> RULES["Operating rules<br/>clamp or refuse"]
    OBS -. "true state" .-> RULES
    RULES --> APPLY["Hold applied<br/>by the train"]
    RULES --> AUDIT["Decision audit"]
```

- **Pipeline.** One call per departure: build a read-only snapshot of the true state, add realistic prediction error, ask the strategy, then check the requested hold against the operating rules using the true state. [`simulator/control/decision.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/control/decision.py), [`observation_builder.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/control/observation_builder.py), [`prediction_error.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/control/prediction_error.py)
- **Break-even and hold search.** For each candidate hold, the expected number of passengers it catches is worked out from walking-time distributions, and the hold is worth it only if the waiting time it saves them is more than the delay it adds for passengers already on board (in passenger-seconds). The search tries holds from 0 up to the maximum and keeps the best one. [`expected_arrivals.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/control/expected_arrivals.py), [`walking_cdf.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/control/walking_cdf.py), [`break_even.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/control/break_even.py), [`hold_search.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/control/hold_search.py)
- **Six strategies** behind one interface: no control, schedule-based holding, headway regulation, connection protection, rolling horizon and adaptive. [`simulator/control/strategies/`](https://github.com/team-exception-handlers/TransitSync/tree/main/simulator/control/strategies), [`registry.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/control/registry.py)
- **Rolling horizon.** Looks at the train's next stations together, forecasts how a hold now moves the following visits, and subtracts the extra delay it causes downstream. [`rolling_horizon.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/control/rolling_horizon.py), [`downstream.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/control/downstream.py), [`bounded_search.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/control/bounded_search.py)
- **Adaptive.** Measures how irregular the service is from recent departure headways, and switches each line and platform between connection protection and headway regulation when it crosses a threshold. [`strategies/adaptive.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/control/strategies/adaptive.py), [`irregularity.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/control/irregularity.py)
- **Operating rules.** Holds over the maximum are clamped or refused, depending on the scenario's rules, and a train that is already delayed by a hold can't be held again (the one-hop rule). Strategies can only propose holds, so no strategy can break a rule. [`rules.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/control/rules.py)
- **Decision audit.** Every decision is written out with its inputs and every candidate, so it can be recalculated by hand. [`decision_audit.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/control/decision_audit.py)

## 6. From a run to the screen

- **Running a scenario from the API.** The run endpoint loads the demo scenario for the chosen connection, applies the user's settings, runs the simulator and caches the result. Identical requests that arrive at the same time share one run. [`api/simulation_run.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/api/simulation_run.py)
- **Event log to station view.** Train events, hold decisions, mode switches and passenger journeys are converted into map positions. Each passenger's walk is spread along the platform, the corridor's bends and the connecting platform, with queueing at the corridor's bottleneck. [`api/station_view.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/api/station_view.py), [`api/passenger_tracks.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/api/passenger_tracks.py)
- **Playback.** One animation-frame clock drives the playback store. For each frame, the positions of trains and passengers are worked out from the run data, moving along the corridor path rather than in a straight line. [`web/src/lib/playback-clock.ts`](https://github.com/team-exception-handlers/TransitSync/blob/main/web/src/lib/playback-clock.ts), [`getNetworkSnapshot.ts`](https://github.com/team-exception-handlers/TransitSync/blob/main/web/src/lib/getNetworkSnapshot.ts), [`interpolateAlongCorridor.ts`](https://github.com/team-exception-handlers/TransitSync/blob/main/web/src/lib/interpolateAlongCorridor.ts)
- **Stable passenger sampling.** When there are too many passengers to draw, a fixed subset is picked from a hash of each passenger's ID, so markers don't jump around between frames, and the true count is shown next to them. [`samplePassengers.ts`](https://github.com/team-exception-handlers/TransitSync/blob/main/web/src/lib/samplePassengers.ts)
