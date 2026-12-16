# Architecture

## As-built architecture (Release 1)

What is in the code at Release 1. The [target architecture](#target-architecture-planned) further down is the full design; parts of it are not built yet.

```mermaid
flowchart LR
    subgraph Web ["Web app (React + TypeScript)"]
        direction TB
        PICKER["Connection picker<br/>+ run settings"]
        STORE["Playback store<br/>(Zustand)"]
        VIEW["Station view<br/>(Canvas 2D)"]
        PICKER --> STORE --> VIEW
    end

    subgraph API ["API (FastAPI + Pydantic)"]
        direction TB
        ROUTES["Endpoints<br/>/connections<br/>/station-layout<br/>/simulation/run"]
        VALIDATE["Validate settings"]
        FORMAT["Event log →<br/>station-view format"]
        ROUTES --> VALIDATE
    end

    subgraph Sim ["Simulator (Python + NumPy)"]
        direction TB
        ENGINE["Event engine<br/>(heapq queue + clock)"]
        ENTITIES["Trains, passengers,<br/>transfers"]
        DECISION["Decision engine<br/>(6 strategies)"]
        RULES["Operating rules: max hold,<br/>min gap, one-hop"]
        ENGINE --> ENTITIES --> DECISION --> RULES
    end

    subgraph Data ["Data"]
        direction TB
        GTFS["STM + REM<br/>GTFS feeds"]
        SUPA[("Supabase<br/>(PostgreSQL)")]
        REF["Reference<br/>network JSON"]
        GTFS --> SUPA -->|extraction scripts| REF
    end

    PICKER -->|HTTP / JSON| ROUTES
    VALIDATE -->|run settings| ENGINE
    Sim -->|event log| FORMAT
    FORMAT --> VIEW
    REF --> Sim
```

Strategies only propose holds. The simulator checks every hold against the operating rules, so no strategy can bypass them.

## As-built domain model (Release 1)

```mermaid
flowchart LR
    subgraph Network ["Transit network and passengers"]
        STATION["Station<br/>3 REM–Metro interchanges"]
        PLATFORM["Platform<br/>line, direction, queue"]
        CORRIDOR["TransferCorridor<br/>links 2 platforms, walking times"]
        PASSENGER["Passenger<br/>origin, destination"]
        TRAIN["Train<br/>capacity, load, delay"]
        STATION -->|has many| PLATFORM
        STATION -->|has| CORRIDOR
        PASSENGER -->|waits at| PLATFORM
        PASSENGER -->|uses| CORRIDOR
        TRAIN -->|carries| PASSENGER
    end

    subgraph Decision ["Decision engine"]
        SNAP["ObservationSnapshot<br/>immutable true state"]
        ERR["PredictionErrorModel<br/>adds κ-scaled error"]
        CTRL["DecisionController<br/>«interface»"]
        STRATS["Strategies<br/>No control · Schedule · Headway<br/>Connection protection<br/>Rolling horizon · Adaptive"]
        ENF["ConstraintEnforcer<br/>clamps or refuses holds"]
        AUDIT["DecisionAuditLog<br/>requested vs applied hold"]
        SNAP -->|copy| ERR
        ERR -->|estimate| CTRL
        STRATS -.->|implement| CTRL
        CTRL -->|requests hold| ENF
        ENF -->|logs| AUDIT
    end
```

Strategy pattern: all 6 strategies share one interface. Holds are checked against the true state, not the estimate.

## What changed in Release 2 (Iterations 5 and 6)

The Release 1 diagrams above still describe the core: the event engine, the decision engine and the operating rules kept their shape, and every hold still goes through the operating rules. Release 2 added screens, endpoints and services around that core. Following the rule at the end of this page, this section shows only the additions.

```mermaid
flowchart LR
    subgraph Web ["Web app: five sidebar screens"]
        direction TB
        SETUP["Scenario setup<br/>presets, examples,<br/>parameters, run length"]
        STATIONV["Station view<br/>(Release 1 playback)"]
        COMPARE["Compare<br/>holding vs no holding,<br/>follow a passenger"]
        RESULTS["Results<br/>delay over time, histogram,<br/>CSV / PNG / SVG export"]
        SOURCES["Sources<br/>each input, its source<br/>and confidence label"]
    end

    subgraph API ["API (FastAPI)"]
        direction TB
        LIMITS["Run limits<br/>429 rate, 503 slots, 504 time"]
        RUN["POST /simulation/run<br/>one hour or full day"]
        CMP["POST /simulation/comparison"]
        PAIRED["POST /simulation/paired-comparison<br/>average of 10 paired runs"]
        APIONLY["API only, no screen yet:<br/>passenger-comparison,<br/>replication-comparison,<br/>GET /simulation/sensitivity"]
        RES["GET /simulation/runs/id/results"]
        PARAMS["GET /parameters<br/>GET /scenario/presets"]
        CACHE[("Run cache<br/>8 most recent runs")]
        LIMITS --> RUN
        LIMITS --> CMP
        LIMITS --> PAIRED
        LIMITS --> APIONLY
        RUN --> CACHE
        CMP --> CACHE
        RES --> CACHE
    end

    subgraph Sim ["Simulator"]
        direction TB
        SCEN["Scenario parameters<br/>and headway re-timing"]
        CORE["Event and decision engine<br/>(Release 1 core)"]
        FAST["Numba prediction kernel,<br/>bounded estimate store"]
        PROV["Parameter provenance"]
        SCEN --> CORE --> FAST
    end

    SETUP -->|run| RUN
    STATIONV -->|replays| RUN
    COMPARE -->|pair| CMP
    COMPARE -->|average of 10| PAIRED
    RESULTS -->|read| RES
    SETUP -->|values| PARAMS
    SOURCES -->|values| PARAMS
    CACHE -.->|cache miss| SCEN
    PARAMS --> PROV
```

| Addition | Layer | Main files | Stories and PRs |
|---|---|---|---|
| Five sidebar screens. A Zustand view store picks the screen instead of a router, so switching screens never resets playback or the loaded run | Web app | [`web/src/views/`](https://github.com/team-exception-handlers/TransitSync/tree/main/web/src/views), [`use-view-store.ts`](https://github.com/team-exception-handlers/TransitSync/blob/main/web/src/store/use-view-store.ts), [`app.tsx`](https://github.com/team-exception-handlers/TransitSync/blob/main/web/src/app.tsx) | US-4.1, [#409](https://github.com/team-exception-handlers/TransitSync/pull/409) |
| Paired comparison: a holding run and a no-holding run of the same connection share one seed (common random numbers), and their passengers are matched to find who was helped or harmed | API | [`simulation_comparison.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/api/simulation_comparison.py), [`passenger_outcomes.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/api/passenger_outcomes.py), [`passenger_split.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/api/passenger_split.py) | US-4.1, US-4.3, US-6.1, [#405](https://github.com/team-exception-handlers/TransitSync/pull/405), [#409](https://github.com/team-exception-handlers/TransitSync/pull/409), [#418](https://github.com/team-exception-handlers/TransitSync/pull/418) |
| Replications: R paired runs with seeds spawned from one master seed, a confidence interval and the required replication count. The Compare screen shows the average of 10 paired runs | API, web app | [`simulation_replication.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/api/simulation_replication.py), [`paired_comparison.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/api/paired_comparison.py), [`paired-comparison.ts`](https://github.com/team-exception-handlers/TransitSync/blob/main/web/src/lib/paired-comparison.ts) | US-6.2, [#440](https://github.com/team-exception-handlers/TransitSync/pull/440), [#487](https://github.com/team-exception-handlers/TransitSync/pull/487), [#541](https://github.com/team-exception-handlers/TransitSync/pull/541), [#548](https://github.com/team-exception-handlers/TransitSync/pull/548), [#550](https://github.com/team-exception-handlers/TransitSync/pull/550) |
| Results read model: connection metrics, delay over time, connection-time distribution and export data, all computed from a cached run's event log | API, web app | [`run_results.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/api/run_results.py), [`passenger_metrics.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/api/passenger_metrics.py), [`connection_time_distribution.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/api/connection_time_distribution.py), [`results-view.tsx`](https://github.com/team-exception-handlers/TransitSync/blob/main/web/src/views/results-view.tsx) | US-6.4, US-6.5, US-6.7, [#403](https://github.com/team-exception-handlers/TransitSync/pull/403), [#407](https://github.com/team-exception-handlers/TransitSync/pull/407), [#410](https://github.com/team-exception-handlers/TransitSync/pull/410), [#441](https://github.com/team-exception-handlers/TransitSync/pull/441), [#443](https://github.com/team-exception-handlers/TransitSync/pull/443), [#481](https://github.com/team-exception-handlers/TransitSync/pull/481), [#513](https://github.com/team-exception-handlers/TransitSync/pull/513) |
| User-set demand and service values and time-of-day presets override the scenario file; a metro line can be re-timed to the chosen headway | Simulator, API | [`scenario_parameters.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/scenario_parameters.py), [`frequency.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/trains/frequency.py), [`scenario_presets.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/api/scenario_presets.py) | US-5.1, US-5.2, [#422](https://github.com/team-exception-handlers/TransitSync/pull/422), [#423](https://github.com/team-exception-handlers/TransitSync/pull/423), [#424](https://github.com/team-exception-handlers/TransitSync/pull/424), [#425](https://github.com/team-exception-handlers/TransitSync/pull/425) |
| Parameter provenance: each input's source and confidence label (measured, published, estimated or assumed) comes from committed config | Simulator, API, web app | [`parameter_provenance.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/parameter_provenance.py), [`parameter_provenance.json`](https://github.com/team-exception-handlers/TransitSync/blob/main/config/parameter_provenance.json), [`sources-view.tsx`](https://github.com/team-exception-handlers/TransitSync/blob/main/web/src/components/sources-view.tsx) | US-7.1, US-7.2, [#398](https://github.com/team-exception-handlers/TransitSync/pull/398), [#402](https://github.com/team-exception-handlers/TransitSync/pull/402), [#415](https://github.com/team-exception-handlers/TransitSync/pull/415) |
| Faster decisions: decision audits are streamed with a bounded estimate store, and train estimates use a Numba-compiled kernel with the same arithmetic | Simulator | [`estimate_store.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/control/estimate_store.py), [`compiled_prediction.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/control/compiled_prediction.py) | [#412](https://github.com/team-exception-handlers/TransitSync/issues/412), [#420](https://github.com/team-exception-handlers/TransitSync/pull/420), [#427](https://github.com/team-exception-handlers/TransitSync/pull/427), [#430](https://github.com/team-exception-handlers/TransitSync/pull/430) |
| Run limits: a per-client rate limit, run slots and a time limit wrap every simulation route. The API owns the clock; the simulator only gets a per-event callback, so runs stay deterministic | API | [`run_limits.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/api/run_limits.py) | Release 1 feedback, [#490](https://github.com/team-exception-handlers/TransitSync/pull/490) |
| Run length: one hour or a full service day (05:30 to 02:00) | API | [`run_length.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/api/run_length.py) | US-8.1, [#507](https://github.com/team-exception-handlers/TransitSync/pull/507) |
| Sensitivity analysis: low, default and high runs for each configured parameter, swept in the background when the API starts | API | [`sensitivity_analysis.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/api/sensitivity_analysis.py), [`sensitivity_ranges.json`](https://github.com/team-exception-handlers/TransitSync/blob/main/config/sensitivity_ranges.json) | US-9.1, [#514](https://github.com/team-exception-handlers/TransitSync/pull/514) |

The layer rules from Release 1 still hold: the simulator never imports the API or the scripts, and the web app only talks to the API over HTTP. The new API modules read the event log and the run cache; none of them changes simulator state.

## Directory structure

The folders in the [repository](https://github.com/team-exception-handlers/TransitSync) follow the layers in the as-built architecture above. Each layer only depends on the layers below it: the web app only talks to the API over HTTP, the API calls the simulator, and the simulator never imports anything from the API or the scripts.

| Folder | Layer in the architecture | What's in it |
|---|---|---|
| [`web/src/views/`](https://github.com/team-exception-handlers/TransitSync/tree/main/web/src/views) | Web app: screens | One component per sidebar screen: station view, compare, results and scenario setup (the Sources screen is in `components/`) |
| [`web/src/components/`](https://github.com/team-exception-handlers/TransitSync/tree/main/web/src/components) | Web app: views | React components: station canvas, playback controls and timeline, connection picker, run settings panel, decision view, charts, export control, provenance badges and the sources table |
| [`web/src/store/`](https://github.com/team-exception-handlers/TransitSync/tree/main/web/src/store) | Web app: stores | Zustand stores for playback, run settings, the comparison, the active screen and the connection-time distribution |
| [`web/src/lib/`](https://github.com/team-exception-handlers/TransitSync/tree/main/web/src/lib) | Web app: client logic | API client, playback clock, snapshot and corridor interpolation, passenger sampling, response validation |
| [`web/src/types/`](https://github.com/team-exception-handlers/TransitSync/tree/main/web/src/types), [`web/src/data/`](https://github.com/team-exception-handlers/TransitSync/tree/main/web/src/data) | Web app | TypeScript types for API data, and bundled sample data used when no API is configured |
| [`api/`](https://github.com/team-exception-handlers/TransitSync/tree/main/api) | API | FastAPI routes (`main.py`), settings validation, the simulation run service and cache (`simulation_run.py`), the conversion from the event log to the station-view format (`station_view.py`, `passenger_tracks.py`), the comparison, replication, results and sensitivity services, and the run limits |
| [`simulator/engine/`](https://github.com/team-exception-handlers/TransitSync/tree/main/simulator/engine) | Simulator: event engine | Event queue and clock, event types, runner, random streams, event log writers, walking-time sampler |
| [`simulator/trains/`](https://github.com/team-exception-handlers/TransitSync/tree/main/simulator/trains), [`simulator/passengers/`](https://github.com/team-exception-handlers/TransitSync/tree/main/simulator/passengers) | Simulator: trains, passengers, transfers | Train movement, spacing, headway re-timing, departure timing, suspensions, door throughput and disruptions; passenger demand, generation, corridors and platform queues |
| [`simulator/control/`](https://github.com/team-exception-handlers/TransitSync/tree/main/simulator/control) | Simulator: decision engine and operating rules | Decision pipeline, observation builder, prediction error, break-even and hold search, rolling horizon, operating rules, decision audit, and the six strategies in [`strategies/`](https://github.com/team-exception-handlers/TransitSync/tree/main/simulator/control/strategies) |
| [`simulator/`](https://github.com/team-exception-handlers/TransitSync/tree/main/simulator) (top level) | Simulator: shared model | Network model, timetables, scenarios, scenario parameters, parameter provenance and disruption presets |
| [`scripts/`](https://github.com/team-exception-handlers/TransitSync/tree/main/scripts) | Data: extraction scripts | Read the GTFS feeds from Supabase and generate the reference network; `benchmark_simulation.py` times runs for the Performance page |
| [`config/`](https://github.com/team-exception-handlers/TransitSync/tree/main/config) | Data: reference network JSON | The extracted network (`reference_network/`), demo scenarios (`scenarios/`), station map geometry, the interchange mapping, parameter sources (`parameter_provenance.json`) and sensitivity ranges (`sensitivity_ranges.json`) |
| [`tests/`](https://github.com/team-exception-handlers/TransitSync/tree/main/tests), [`web/tests/`](https://github.com/team-exception-handlers/TransitSync/tree/main/web/tests) | Tests | The same layout as the code they test (`tests/simulator/control/` tests `simulator/control/`, and so on) |
| [`.github/workflows/`](https://github.com/team-exception-handlers/TransitSync/tree/main/.github/workflows), [`Dockerfile`](https://github.com/team-exception-handlers/TransitSync/blob/main/Dockerfile), [`docker-compose.yml`](https://github.com/team-exception-handlers/TransitSync/blob/main/docker-compose.yml), [`.claude/skills/`](https://github.com/team-exception-handlers/TransitSync/tree/main/.claude/skills) | Tooling | CI pipelines, containers and the shared coding instructions for AI assistants |

One exception to keep in mind: the runner in `simulator/engine/` imports the decision audit writer and the post-run checks from `simulator/control/`, so the engine is not fully independent of the decision layer.

## Target architecture (planned)

The full design. Not built yet: the D3.js charts and the PapaParse / html2canvas exporters, SciPy fitting, Pandas metrics, the SQLAlchemy / PostgreSQL persistence tier for scenarios and run manifests, and the `/scenarios`, `/runs`, `/sweep` and `/export` endpoints. Today the GTFS feeds are stored in Supabase (PostgreSQL) and only the offline extraction scripts read them. These parts are marked *(planned)* in the diagrams.

```mermaid
flowchart TB
    %% External Data Source
    subgraph Ingestion ["External Data and Ingestion Pipeline"]
        GTFS_DATA["Public GTFS Feeds<br/>(STM Metro & CDPQ REM)"]
        GTFS_PARSER["GTFS Parser & Schedule Ingestion<br/>(Static Timetables, Headways, Track Topology)"]
        GTFS_DATA --> GTFS_PARSER
    end

    %% Frontend Tier
    subgraph Client ["Presentation Tier (React + TypeScript)"]
        direction TB
        UI["UI & Scenario Controls<br/>(Parameter Sliders, Delays, Presets)"]
        ZUSTAND["Global State & Playback Store<br/>(Zustand: Synchronized Dual Clock)"]
        CANVAS["Station Transfer Canvas<br/>(Canvas 2D: Passenger Markers & Trains)"]
        D3["Results & Visual Analytics<br/>(D3.js: Paired Dual-Series, Histograms, Spreads)<br/><i>(planned)</i>"]
        EXPORTER["Client Exporters<br/>(PapaParse CSV & html2canvas Images)<br/><i>(planned)</i>"]
        
        UI -->|User Actions & Scrubbing| ZUSTAND
        ZUSTAND -->|Frame Clock & Interpolation| CANVAS
        ZUSTAND -->|State Sync & Filters| D3
        D3 -.->|Chart Render Node| EXPORTER
    end

    %% Backend Gateway
    subgraph Gateway ["Application & API Tier (FastAPI)"]
        direction TB
        ROUTER["REST API Endpoints<br/>(planned: /scenarios, /runs, /sweep, /export)"]
        PYDANTIC["Validation & Clamping Layer<br/>(Pydantic: Schema & Range Checks)"]
        ORCHESTRATOR["Scenario & Paired Run Orchestrator<br/>(Seed Pairing, Dispatching Holding vs. No-Holding)"]
        
        ROUTER --> PYDANTIC
        PYDANTIC --> ORCHESTRATOR
    end

    %% Simulation & Decision Core
    subgraph Core ["Simulation & Decision Engine (Python)"]
        direction TB
        
        subgraph DES ["Discrete-Event Engine (heapq)"]
            SIM_QUEUE["Priority Event Queue & Clock<br/>(Deterministic Advances)"]
            TRAIN_LOGIC["Train Kinematics & Delay Propagation<br/>(Dwell Congestion, Headway Slack, Knock-On Delays)"]
            PASSENGER_LOGIC["Passenger Movement & Corridors<br/>(Pulsed Burst Arrivals, Corridor Queueing)"]
            SIM_QUEUE --> TRAIN_LOGIC
            SIM_QUEUE --> PASSENGER_LOGIC
        end

        subgraph MathStats ["Stochastic & Statistical Models (NumPy; SciPy planned)"]
            CRN["CRN Stream Manager<br/>(Isolated Random Substreams)"]
            DIST["Distributions & Fitting<br/>(Lognormal Walking Times, Gamma Delays)"]
            CRN --> DIST
        end

        subgraph DecisionSystem ["Decision & Safety Subsystem"]
            OBS_BUILDER["Observation Builder<br/>(Immutable True Snapshot)"]
            PRED_ERROR["Prediction Error Model<br/>(Horizon-Scaled Error, κ per Value)"]
            CONTROLLER["Multi-Strategy Controller<br/>(Break-Even Calculation, Rolling-Horizon, Adaptive Mode)"]
            SAFETY["Constraint Enforcer & Operating Rules<br/>(Max Hold Cap, Safe Headway Gap, One-Hop Rule)"]
            
            OBS_BUILDER --> PRED_ERROR
            PRED_ERROR -->|Estimated Snapshot| CONTROLLER
            OBS_BUILDER -.->|True Snapshot for Rule Checks| SAFETY
            CONTROLLER -->|Requested Hold| SAFETY
        end

        subgraph Analytics ["Metrics & Aggregation (Pandas, planned)"]
            METRIC_CALC["Metric Processor<br/>(Helped vs. Harmed, Bucketed Delays, 95th Percentiles)"]
        end

        DIST --> PASSENGER_LOGIC
        DIST --> TRAIN_LOGIC
        CRN -->|prediction_errors Stream| PRED_ERROR
        TRAIN_LOGIC -->|Departure Event Check| OBS_BUILDER
        SAFETY -->|Validated / Clamped Action| SIM_QUEUE
        PASSENGER_LOGIC --> METRIC_CALC
        TRAIN_LOGIC --> METRIC_CALC
    end

    %% Persistence Tier
    subgraph DB ["Persistence Tier (PostgreSQL, planned)"]
        ORM["SQLAlchemy ORM Layer"]
        POSTGRES[("PostgreSQL Database<br/>- Saved Scenarios & Presets<br/>- Run Manifests & Seeds<br/>- Decision Audit Logs<br/>- Precomputed Sweeps")]
        ORM --- POSTGRES
    end

    %% Inter-Tier Connections
    GTFS_PARSER -->|Seed Initial Timetables| ORM
    UI -->|"HTTP / JSON (Run Requests & Config)"| ROUTER
    ROUTER -->|"HTTP / JSON (Responses)"| UI
    ORCHESTRATOR -->|"CRUD Operations"| ORM
    ORM -->|"Manifests & Config"| ORCHESTRATOR
    ORCHESTRATOR -->|Initialize Paired Runs with Master Seed| Core
    METRIC_CALC -->|Aggregated Results & Decision Logs| ROUTER
    ROUTER -->|Payloads: Frame Events, Metrics, Audit Data| ZUSTAND
```
## System layers (target)

```mermaid
flowchart TB
    %% Presentation Layer
    subgraph Presentation ["Presentation Layer (Client-Side)"]
        direction LR
        VIEWS["React Views & Playback Controls"]
        STORE["Zustand Global Store"]
        RENDER["Canvas 2D / D3.js Renderers<br/>(D3.js planned)"]
        
        VIEWS ~~~ STORE ~~~ RENDER
    end

    %% Application Layer
    subgraph Application ["Application / Service Layer (API)"]
        direction LR
        ROUTER["FastAPI Route Handlers"]
        ORCHESTRATOR["Scenario & Run Orchestrator"]
        COMPARATOR["Paired Run Comparator"]
        
        ROUTER ~~~ ORCHESTRATOR ~~~ COMPARATOR
    end

    %% Domain Layer (Pure Python)
    subgraph Domain ["Domain Layer (Core Business Logic - Pure Python)"]
        direction TB
        
        subgraph Sim ["Simulation Sub-domain"]
            DES["Event Loop (heapq)"]
            ENTITIES["Train & Passenger Entities"]
        end
        
        subgraph Dec ["Decision Sub-domain"]
            STRAT["Holding Strategies & Break-Even Logic"]
            RULES["Safety Constraints (Min Gap, Hold Caps)"]
        end
        
        subgraph Stat ["Statistics Sub-domain"]
            CRN["CRN Stream Manager"]
            METRICS["Metric Aggregation"]
        end
    end

    %% Infrastructure Layer
    subgraph Infrastructure ["Infrastructure & Persistence Layer"]
        direction LR
        GTFS["GTFS Feed Parsers"]
        ORM["SQLAlchemy ORM Repositories<br/>(planned)"]
        DB[("PostgreSQL Database<br/>(planned)")]
        
        GTFS ~~~ ORM ~~~ DB
    end

    %% Cross-Layer Dependencies
    Presentation -->|"HTTP / REST / JSON"| Application
    Application -->|"Instantiates & Executes"| Domain
    Application -->|"Data Access & Storage"| Infrastructure
    
    %% Note to illustrate Dependency Inversion / Isolation
    classDef pureDomain fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    class Domain pureDomain;
```
## Domain model and class diagrams (target)

The full target design. The [as-built domain model](#as-built-domain-model-release-1) at the top of the page shows what is in the code at Release 1.

```mermaid
classDiagram
    %% Core Transit Network Topology
    class TransitNetwork {
        +String name
        +getStations() List~Station~
        +getLines() List~Line~
    }

    class Line {
        +String name
        +String operator
        +HeadwaySchedule schedule
    }

    class Station {
        +String name
        +String type
    }

    class Platform {
        +String lineName
        +String direction
        +List~Passenger~ waitingQueue
    }

    class TransferCorridor {
        +int throughputLimitPerMin
        +int queueCapacity
        +Distribution walkingTimeDist
        +processMovement(TransferBurst)
    }

    %% Simulation Entities
    class Train {
        +String id
        +int capacity
        +int onboardLoad
        +float currentDelay
        +float layoverSlack
        +board(List~Passenger~)
        +alight() List~Passenger~
    }

    class Passenger {
        +String id
        +String origin
        +String destination
        +float walkingSpeed
        +String connectionStatus
    }

    class TransferBurst {
        +float arrivalTime
        +int groupSize
        +generateArrivals()
    }

    class PassengerEventRecord {
        +String passengerId
        +String groupId
        +String trainId
        +String platformId
        +String eventType
        +float timestamp
    }

    %% Decision Engine & Strategies
    class DecisionController {
        <<interface>>
        +evaluate(obs: ObservationSnapshot) HoldAction
    }

    class NoControlBaseline {
        +evaluate(obs: ObservationSnapshot) HoldAction
    }

    class HeadwayRegulator {
        +float targetHeadway
        +evaluate(obs: ObservationSnapshot) HoldAction
    }

    class PredictiveConnectionProtector {
        +evaluate(obs: ObservationSnapshot) HoldAction
        -calculateBreakEven() float
    }

    class RollingHorizonController {
        +evaluate(obs: ObservationSnapshot) HoldAction
        -evaluateDownstreamImpact() float
    }

    class ConstraintEnforcer {
        +List~OperatingRule~ rules
        +validate(action: HoldAction) HoldAction
    }

    class OperatingRule {
        +String ruleName
        +float threshold
        +isViolated(action: HoldAction) bool
    }

    class ObservationSnapshot {
        +float simulatedTime
        +List~TrainState~ trains
        +List~PlatformState~ platforms
    }

    class PredictionErrorModel {
        +PredictionErrorSettings settings
        +apply(truth: ObservationSnapshot) ObservationSnapshot
    }

    class PredictionErrorSettings {
        +float arrivalKappa
        +float transferKappa
        +float loadKappa
        +perfectInformation() bool
    }

    %% Analytics & Audit
    class RunManifest {
        +String seed
        +String codeVersion
        +ParameterSet parameters
    }

    class DecisionAuditLog {
        +float timestamp
        +String reason
        +HoldAction requestedAction
        +HoldAction appliedAction
    }

    class PairedComparisonResult {
        +computeDifferences()
        +getHelpedVsHarmed()
    }

    %% Structural Relationships (Network)
    TransitNetwork "1" *-- "*" Line : contains
    TransitNetwork "1" *-- "*" Station : contains
    Line "1" *-- "*" Train : operates
    Station "1" *-- "*" Platform : contains
    Station "1" *-- "1..*" TransferCorridor : contains
    Platform "2" <-- "1" TransferCorridor : connects

    %% Dynamic Relationships (Simulation)
    Train "1" o-- "*" Passenger : carries
    Platform "1" o-- "*" Passenger : waits at
    TransferBurst "*" --> "1" Train : triggered by
    Passenger "1" *-- "*" PassengerEventRecord : generates

    %% Strategy Pattern (Decision Engine)
    DecisionController <|.. NoControlBaseline
    DecisionController <|.. HeadwayRegulator
    DecisionController <|.. PredictiveConnectionProtector
    DecisionController <|.. RollingHorizonController

    DecisionController ..> ObservationSnapshot : reads
    PredictionErrorModel "1" *-- "1" PredictionErrorSettings : scaled by
    PredictionErrorModel ..> ObservationSnapshot : returns estimated copy
    DecisionController --> ConstraintEnforcer : submits action to
    ConstraintEnforcer "1" *-- "*" OperatingRule : enforces

    %% Data & Audit Relationships
    RunManifest "1" *-- "*" DecisionAuditLog : records
    PairedComparisonResult --> "2" RunManifest : compares
```
## Sequence Diagram (Train Arrival and Hold Evaluation)
```mermaid
sequenceDiagram
    participant EQ as EventQueue
    participant TR as Train
    participant PL as Transfer Corridor
    participant OB as Observation Builder
    participant PE as Prediction Error Model
    participant DC as Decision Controller
    participant CE as Constraint Enforcer

    autonumber

    %% 1. Train Arrival and Passenger Generation
    EQ->>TR: trigger(TrainArrival)
    activate TR
    TR->>PL: generateTransferBurst(alightingPassengers)
    activate PL
    Note right of PL: Applies right-skewed walking time<br/>distribution and corridor throughput limits
    PL-->>TR: passengers queued
    deactivate PL
    
    %% 2. Pre-Departure Evaluation
    Note over EQ,TR: Calculated dwell time elapses
    EQ->>TR: trigger(DepartureDue)
    
    TR->>OB: requestState()
    activate OB
    Note right of OB: Captures the immutable<br/>true state
    OB->>PE: true ObservationSnapshot
    deactivate OB
    activate PE
    Note right of PE: estimate = true + κ·e<br/>e ~ Normal(0, σ(τ)²) from its own seeded stream<br/>κ = 0 is perfect information (upper bound)
    PE-->>DC: estimated ObservationSnapshot
    deactivate PE
    
    %% 3. Strategy Execution (Break-Even Logic)
    activate DC
    Note right of DC: Evaluates candidate hold lengths:<br/>Calculates (Time Saved for Connections)<br/>vs (Time Lost by Onboard Passengers)
    DC-->>CE: submit proposed HoldAction(duration)
    deactivate DC
    
    %% 4. Constraint and Safety Rule Enforcement
    activate CE
    Note right of CE: Checks the true snapshot (not the estimate)<br/>against Operating Rules:<br/>1. Max Hold Cap<br/>2. Minimum Safe Headway Gap<br/>3. One-Hop Anti-Cascading Rule
    
    alt Action breaks rules but is clampable
        CE-->>TR: return Clamped HoldAction (reduced duration)
    else Action violates strict constraints
        CE-->>TR: return Refused (duration = 0)
    else Action within limits
        CE-->>TR: return Approved HoldAction
    end
    deactivate CE
    
    %% 5. Simulation State Update
    TR->>EQ: schedule(Hold, currentTime) with requested and applied duration
    alt duration > 0
        Note left of TR: Train sets internal delayed-by-system flag
        TR->>EQ: schedule(HoldEnd, currentTime + duration)
        deactivate TR
        Note over EQ,TR: Passengers can keep boarding during the hold
        EQ->>TR: trigger(HoldEnd)
        activate TR
        TR->>EQ: schedule(TrainDeparture, currentTime) with final B, A, L
    else duration == 0
        TR->>EQ: schedule(TrainDeparture, currentTime) with final B, A, L
    end
    deactivate TR

    %% 6. Departure
    EQ->>TR: trigger(TrainDeparture)
    TR->>EQ: schedule(TrainArrival, nextStation)
```

## State Diagrams (Train and Transferring Passenger)

A state diagram shows the states one object can be in and the events that move it from one state to the next. Each arrow is labelled `event [guard] / action`: the event that causes the change, an optional condition (the guard) that must be true, and what the simulator does during the change. A diamond is a choice point where the guards decide the next state. A large rounded box that holds other states is a composite state. Event names match `simulator/engine/events.py`.

### Train

![UML state diagram of a train in the simulator](https://raw.githubusercontent.com/team-exception-handlers/TransitSync/main/state-diagrams/train-states.png)

Editable draw.io XML: [state-diagrams/train-states-edit-diagram.xml](https://github.com/team-exception-handlers/TransitSync/blob/main/state-diagrams/train-states-edit-diagram.xml) (paste it into draw.io under Extras > Edit Diagram)

Drawn from `simulator/trains/train_component.py`.

- The dwell is the time a train stays at a platform with its doors open. When it ends, `DepartureDue` asks the strategy for a hold, and the operating rules can only shorten or refuse it. A hold longer than 0 s keeps the train in Held until `HoldEnd`.
- A train with no hold can still be kept at the platform by a line suspension or by the minimum gap of 90 s after the previous departure from the same platform (the `TrainComponent` default). `DepartureClearance` checks both again.
- Boarding continues in Dwelling, Held and Waiting to leave, so the counts on `TrainDeparture` include everyone who boarded during a hold.
- At the last stop of a trip with a return trip left, the train frees the platform without a departure. Layover slack (spare time built into the timetable at the terminus) absorbs part of its delay before the next trip starts.

### Transferring passenger

![UML state diagram of a transferring passenger in the simulator](https://raw.githubusercontent.com/team-exception-handlers/TransitSync/main/state-diagrams/passenger-states.png)

Editable draw.io XML: [state-diagrams/passenger-states-edit-diagram.xml](https://github.com/team-exception-handlers/TransitSync/blob/main/state-diagrams/passenger-states-edit-diagram.xml) (paste it into draw.io under Extras > Edit Diagram)

Drawn from `simulator/passengers/` (`PassengerState`, `TransferComponent` and `PlatformQueue`).

- A transfer group is created when the feeder train (the train the passengers transfer from) arrives, and each passenger gets a sampled walking time. `CREATED` only lasts for that instant, so it is not drawn.
- `CorridorArrival` puts the passenger in the corridor queue, which limits how many people per minute reach the platform. `PassengerArrival` fires when they reach it.
- A missed connection is recorded once, either because the train had already left or because the passenger was left behind at departure. The passenger stays in the queue for the next train in both cases.

AI acknowledgement: diagrams drafted with Claude and checked against the simulator code.

## Architecture changes

The station view currently uses the browser's Canvas 2D API, rather than the originally proposed PixiJS/WebGL renderer. `StationCanvas` draws platforms, corridors, trains and sampled passenger markers from deterministic playback snapshots. `fitLayout` preserves the map's aspect ratio; a `ResizeObserver` tracks the available view size, and device-pixel-ratio scaling keeps the canvas sharp. Passenger markers are capped at 60 per selected connection, with the true count displayed alongside the sample. A passenger the user selects by clicking is always added to that sample and drawn with a ring, so following someone never makes their marker disappear ([#237](https://github.com/team-exception-handlers/TransitSync/issues/237)). PixiJS is not a current frontend dependency; a future renderer change would require a separate decision.

| Date | What changed | Why | Related issue or pull request |
|---|---|---|---|
| 2026-10-17 | Event loop changed from SimPy to a custom event queue and clock built on Python's `heapq` | A fixed, documented tie order and byte-identical replays are simpler to guarantee and test with a small queue the team controls | [#8](https://github.com/team-exception-handlers/TransitSync/issues/8) |
| 2026-10-17 | Event schema frozen at version 1: eight event types, one record per transferring passenger, and boarding, alighting and onboard counts for all other riders stored on train departures. `PassengerEventRecord` gains group, train and platform IDs | Per-passenger delay is needed for transfer metrics; individual records for every rider would make full-day logs too large | [#96](https://github.com/team-exception-handlers/TransitSync/issues/96) |
| 2026-10-17 | Fixed tie order for events at the same time: arrival, alighting, passenger arrival, boarding, departure due, hold, departure, missed connection | Required for deterministic runs; follows what happens at a platform in one instant | [#96](https://github.com/team-exception-handlers/TransitSync/issues/96), [#8](https://github.com/team-exception-handlers/TransitSync/issues/8) |
| 2026-10-17 | Sequence diagram: `ScheduledDepartureEvent` is now the `DepartureDue` event; a hold schedules `TrainDeparture` later instead of rescheduling it, the decision is recorded as a `Hold` event, and a departure is always an event, even with no hold | Matches the implemented event types. The hold must be decided when the dwell ends, not at arrival, because prediction error depends on how far ahead the strategy looks (Mathematical Foundations section 7) and Metro dwell depends on who boards during the dwell (section 4) | [#96](https://github.com/team-exception-handlers/TransitSync/issues/96) |
| 2026-10-17 | Event schema version 2: new `HoldEnd` event, processed after `Hold` and before `TrainDeparture` in the tie order. A held train schedules `HoldEnd` at the end of the hold, and the `TrainDeparture` is only created when `HoldEnd` is handled. The scheduler now rejects a `TrainDeparture` that is not at the current time | A departure created at the hold decision would carry boarding (B), alighting (A) and onboard load (L) counts taken before the hold, so anyone boarding during the hold would be missing from the cost of holding. Creating the record when the train actually leaves keeps the counts final | [#102](https://github.com/team-exception-handlers/TransitSync/pull/102) (review), [#96](https://github.com/team-exception-handlers/TransitSync/issues/96) |
| 2026-11-07 | Prediction error moved out of the Observation Builder into a separate Prediction Error Model between the builder and the strategy (high-level, class and sequence diagrams). The strategy receives an estimated copy of the snapshot, the Constraint Enforcer checks holds against the true one, and `ObservationSnapshot.applyHorizonError()` is removed because the snapshot is immutable. Prediction errors draw from their own `prediction_errors` stream | Safety rules belong to the simulator, so holds must be checked against what is actually happening, not against the strategy's estimates. A separate step also keeps all randomness out of the builder and lets the error model be tested on its own (Mathematical Foundations section 7) | [#39](https://github.com/team-exception-handlers/TransitSync/issues/39), [#187](https://github.com/team-exception-handlers/TransitSync/pull/187) |
| 2026-11-22 | New state diagrams for a train and a transferring passenger, with the images and editable draw.io XML in [`state-diagrams/`](https://github.com/team-exception-handlers/TransitSync/tree/main/state-diagrams) | The sequence diagram shows one hold decision. The state diagrams show the full life of a train (dwell, hold, minimum gap, suspension, turnaround) and of a transferring passenger (walk, corridor queue, missed connection, boarding) | [`state-diagrams/`](https://github.com/team-exception-handlers/TransitSync/tree/main/state-diagrams) |
| 2026-11-24 | Five sidebar screens chosen by a Zustand view store, with no router | Release 2 needs comparison, results and sources screens without losing the loaded run or playback position | US-4.1, [#409](https://github.com/team-exception-handlers/TransitSync/pull/409) |
| 2026-11-26 | Scenario parameters and time-of-day presets override the scenario file | Planners change demand and service values without editing JSON | US-5.1, US-5.2, [#422](https://github.com/team-exception-handlers/TransitSync/pull/422) to [#425](https://github.com/team-exception-handlers/TransitSync/pull/425) |
| 2026-12-02 | Decision audits streamed with a bounded estimate store, and a Numba kernel for train estimates | Full-day runs held every estimate in memory and repeated the same arithmetic | [#412](https://github.com/team-exception-handlers/TransitSync/issues/412), [#420](https://github.com/team-exception-handlers/TransitSync/pull/420), [#430](https://github.com/team-exception-handlers/TransitSync/pull/430) |
| 2026-12-03 | Replication comparison with common random numbers and confidence intervals | One paired run cannot show whether a difference is noise | US-6.2, [#440](https://github.com/team-exception-handlers/TransitSync/pull/440), [#487](https://github.com/team-exception-handlers/TransitSync/pull/487) |
| 2026-12-05 | Run limits around every simulation route; the clock stays in the API | Release 1 feedback: the open simulation endpoint had no rate limit, run cap or timeout | [#490](https://github.com/team-exception-handlers/TransitSync/pull/490) |
| 2026-12-07 | Run length field (one hour or full day) on the run request | US-8.1 needs a whole service day in one run | [#507](https://github.com/team-exception-handlers/TransitSync/pull/507) |
| 2026-12-10 | Sensitivity sweeps computed in the background at API startup | The sweep is many runs, so it is ready before the first request | US-9.1, [#514](https://github.com/team-exception-handlers/TransitSync/pull/514) |
| 2026-12-10 | New section "What changed in Release 2" with a diagram of the additions, and an updated folder table | Keep the page matching the code for Release 2 | Release 1 audit |
| 2026-12-16 | Compare shows the average of 10 paired runs with confidence ranges, a strategy selector and a difference summary | One run per side cannot show whether a difference is noise | US-6.2, [#548](https://github.com/team-exception-handlers/TransitSync/pull/548), [#549](https://github.com/team-exception-handlers/TransitSync/pull/549), [#550](https://github.com/team-exception-handlers/TransitSync/pull/550) |
