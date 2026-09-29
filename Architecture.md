# Architecture

## High-level architecture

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
        PIXI["Station Transfer Canvas<br/>(PixiJS WebGL: Passenger & Train Sprites)"]
        D3["Results & Visual Analytics<br/>(D3.js: Paired Dual-Series, Histograms, Spreads)"]
        EXPORTER["Client Exporters<br/>(PapaParse CSV & html2canvas Images)"]
        
        UI -->|User Actions & Scrubbing| ZUSTAND
        ZUSTAND -->|Frame Clock & Interpolation| PIXI
        ZUSTAND -->|State Sync & Filters| D3
        D3 -.->|Chart Render Node| EXPORTER
    end

    %% Backend Gateway
    subgraph Gateway ["Application & API Tier (FastAPI)"]
        direction TB
        ROUTER["REST API Endpoints<br/>(/scenarios, /runs, /sweep, /export)"]
        PYDANTIC["Validation & Clamping Layer<br/>(Pydantic: Schema & Range Checks)"]
        ORCHESTRATOR["Scenario & Paired Run Orchestrator<br/>(Seed Pairing, Dispatching Holding vs. No-Holding)"]
        
        ROUTER --> PYDANTIC
        PYDANTIC --> ORCHESTRATOR
    end

    %% Simulation & Decision Core
    subgraph Core ["Simulation & Decision Engine (Python)"]
        direction TB
        
        subgraph DES ["Discrete-Event Engine (SimPy)"]
            SIM_QUEUE["Priority Event Queue & Clock<br/>(Deterministic Advances)"]
            TRAIN_LOGIC["Train Kinematics & Delay Propagation<br/>(Dwell Congestion, Headway Slack, Knock-On Delays)"]
            PASSENGER_LOGIC["Passenger Movement & Corridors<br/>(Pulsed Burst Arrivals, Corridor Queueing)"]
            SIM_QUEUE --> TRAIN_LOGIC
            SIM_QUEUE --> PASSENGER_LOGIC
        end

        subgraph MathStats ["Stochastic & Statistical Models (NumPy / SciPy)"]
            CRN["CRN Stream Manager<br/>(Isolated Random Substreams)"]
            DIST["Distributions & Fitting<br/>(Lognormal Walking Times, Gamma Delays)"]
            CRN --> DIST
        end

        subgraph DecisionSystem ["Decision & Safety Subsystem"]
            OBS_BUILDER["Observation Builder<br/>(Immutable Snapshot with Horizon Error)"]
            CONTROLLER["Multi-Strategy Controller<br/>(Break-Even Calculation, Rolling-Horizon, Adaptive Mode)"]
            SAFETY["Constraint Enforcer & Operating Rules<br/>(Max Hold Cap, Safe Headway Gap, One-Hop Rule)"]
            
            OBS_BUILDER --> CONTROLLER
            CONTROLLER -->|Requested Hold| SAFETY
        end

        subgraph Analytics ["Metrics & Aggregation (Pandas)"]
            METRIC_CALC["Metric Processor<br/>(Helped vs. Harmed, Bucketed Delays, 95th Percentiles)"]
        end

        DIST --> PASSENGER_LOGIC
        DIST --> TRAIN_LOGIC
        TRAIN_LOGIC -->|Departure Event Check| OBS_BUILDER
        SAFETY -->|Validated / Clamped Action| SIM_QUEUE
        PASSENGER_LOGIC --> METRIC_CALC
        TRAIN_LOGIC --> METRIC_CALC
    end

    %% Persistence Tier
    subgraph DB ["Persistence Tier (PostgreSQL)"]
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
## System layers

```mermaid
flowchart TB
    %% Presentation Layer
    subgraph Presentation ["Presentation Layer (Client-Side)"]
        direction LR
        VIEWS["React Views & Playback Controls"]
        STORE["Zustand Global Store"]
        RENDER["PixiJS / D3.js Renderers"]
        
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
            DES["SimPy Event Loop"]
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
        ORM["SQLAlchemy ORM Repositories"]
        DB[("PostgreSQL Database")]
        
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
## Domain model and class diagrams

_main domain classes and their relationships. Individual stories may link to more detailed diagrams._

## Architecture changes

| Date | What changed | Why | Related issue or pull request |
|---|---|---|---|
| | | | |

For existing diagrams, describe only what changed rather than repeating the entire architecture description.