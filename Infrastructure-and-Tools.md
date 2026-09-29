<table>
  <thead>
    <tr>
      <th>Area</th>
      <th>Tool or technology</th>
      <th>Purpose</th>
      <th>Why we chose it</th>
      <th>Version or link</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="4"><strong>Simulation Engine & Math Logic (Backend)</strong></td>
      <td><strong>Python</strong></td>
      <td>Core backend language for simulation logic, optimization algorithms, and statistical analysis</td>
      <td>Industry standard for mathematical modeling, discrete-event simulation, and transit operations research.</td>
      <td><a href="https://www.python.org/">python.org</a> (v3.12+)</td>
    </tr>
    <tr>
      <td><strong>SimPy</strong></td>
      <td>Process-based discrete-event simulation (DES) engine</td>
      <td>Handles priority event queues and clock progression cleanly; allows modeling train dispatching, platform queues, and knock-on delay propagation without polling.</td>
      <td><a href="https://simpy.readthedocs.io/">simpy.readthedocs.io</a> (v4.1.1)</td>
    </tr>
    <tr>
      <td><strong>NumPy & SciPy</strong></td>
      <td>Scientific computation, probability distributions, and parameter fitting</td>
      <td>Essential for sampling right-skewed walking and dwell times (Lognormal/Gamma), Maximum Likelihood Estimation, and isolating random substreams for Common Random Numbers (CRN) variance reduction.</td>
      <td><a href="https://scipy.org/">scipy.org</a> / <a href="https://numpy.org/">numpy.org</a></td>
    </tr>
    <tr>
      <td><strong>Pandas</strong></td>
      <td>Tabular data manipulation, time bucketing, and metric aggregation</td>
      <td>Efficiently groups passenger records into time buckets, computes median/95th percentiles, and handles helped-versus-harmed group classifications.</td>
      <td><a href="https://pandas.pydata.org/">pandas.pydata.org</a> (v2.2+)</td>
    </tr>
    <tr>
      <td rowspan="2"><strong>Backend API & Data Validation</strong></td>
      <td><strong>FastAPI</strong></td>
      <td>Backend REST API server</td>
      <td>High-performance asynchronous framework in Python; handles scenario configuration, run execution triggers, and simulation result streaming with minimal latency.</td>
      <td><a href="https://fastapi.tiangolo.com/">fastapi.tiangolo.com</a> (v0.115+)</td>
    </tr>
    <tr>
      <td><strong>Pydantic</strong></td>
      <td>Data validation, parameter clamping, and schema definition</td>
      <td>Automatically validates simulation input parameters (e.g., maximum hold caps, headway ranges) and returns structured errors before simulation execution.</td>
      <td><a href="https://docs.pydantic.dev/">docs.pydantic.dev</a> (v2.9+)</td>
    </tr>
    <tr>
      <td rowspan="2"><strong>Frontend Framework & State</strong></td>
      <td><strong>React (with TypeScript)</strong></td>
      <td>Frontend web application framework</td>
      <td>Component-driven architecture with compile-time type safety; prevents state mismatches across complex passenger records, station models, and playback data.</td>
      <td><a href="https://react.dev/">react.dev</a> (v18+)</td>
    </tr>
    <tr>
      <td><strong>Zustand</strong></td>
      <td>Frontend state management for simulation playback and controls</td>
      <td>Provides lightweight, boilerplate-free state management to synchronize the shared simulation clock, scrubbing, rewinding, and variable playback speeds (0.5x, 2x, 10x) across side-by-side views.</td>
      <td><a href="https://zustand-demo.pmnd.rs/">zustand-demo.pmnd.rs</a> (v4.5+)</td>
    </tr>
    <tr>
      <td rowspan="4"><strong>Visualization & Reporting</strong></td>
      <td><strong>PixiJS</strong></td>
      <td>Hardware-accelerated 2D WebGL rendering engine</td>
      <td>Renders and animates thousands of individual passenger sprites and train positions smoothly across station transfer corridors without browser DOM slowdowns.</td>
      <td><a href="https://pixijs.com/">pixijs.com</a> (v8+)</td>
    </tr>
    <tr>
      <td><strong>D3.js</strong></td>
      <td>Data-driven visualization library</td>
      <td>Offers custom SVG/Canvas rendering for dual-series comparison charts, confidence intervals, percentile markers (median and 95th), and sensitivity curves.</td>
      <td><a href="https://d3js.org/">d3js.org</a> (v7+)</td>
    </tr>
    <tr>
      <td><strong>PapaParse</strong></td>
      <td>Client-side CSV generation and parsing</td>
      <td>Converts simulation output datasets into formatted CSV downloads in the browser for user data exports without adding server load.</td>
      <td><a href="https://papaparse.com/">papaparse.com</a> (v5.4+)</td>
    </tr>
    <tr>
      <td><strong>html2canvas</strong></td>
      <td>Client-side visual chart export</td>
      <td>Captures rendered comparison charts and distribution graphs into high-resolution image downloads directly from the user interface.</td>
      <td><a href="https://html2canvas.hertzen.com/">html2canvas.hertzen.com</a> (v1.4+)</td>
    </tr>
    <tr>
      <td rowspan="2"><strong>Database & Persistence</strong></td>
      <td><strong>PostgreSQL</strong></td>
      <td>Primary relational database</td>
      <td>Provides reliable ACID storage for user-saved scenarios, parameter presets (peak/off-peak), and historical run manifests (seeds, code version, active operating rules).</td>
      <td><a href="https://www.postgresql.org/">postgresql.org</a> (v16+)</td>
    </tr>
    <tr>
      <td><strong>SQLAlchemy</strong></td>
      <td>Object-Relational Mapper (ORM)</td>
      <td>Integrates PostgreSQL with FastAPI models cleanly, allowing typed queries and straightforward schema migrations.</td>
      <td><a href="https://www.sqlalchemy.org/">sqlalchemy.org</a> (v2.0+)</td>
    </tr>
    <tr>
      <td rowspan="2"><strong>Testing & Verification</strong></td>
      <td><strong>Pytest & Hypothesis</strong></td>
      <td>Backend unit and property-based testing framework</td>
      <td>Hypothesis enables automated generation of edge-case scenarios to guarantee that safety limits (e.g., minimum headway gap, maximum hold length) are never breached.</td>
      <td><a href="https://docs.pytest.org/">pytest.org</a> / <a href="https://hypothesis.readthedocs.io/">hypothesis.readthedocs.io</a></td>
    </tr>
    <tr>
      <td><strong>Playwright</strong></td>
      <td>End-to-end (E2E) and blackbox UI testing</td>
      <td>Automates browser workflows to verify playback controls, parameter inputs, scenario comparisons, and error state handling.</td>
      <td><a href="https://playwright.dev/">playwright.dev</a> (v1.47+)</td>
    </tr>
    <tr>
      <td rowspan="2"><strong>DevOps & CI/CD</strong></td>
      <td><strong>Docker & Docker Compose</strong></td>
      <td>Containerization and local environment orchestration</td>
      <td>Packages the backend engine, API, database, and frontend to guarantee consistent runtime environments and cross-platform seed determinism.</td>
      <td><a href="https://www.docker.com/">docker.com</a> (v27+)</td>
    </tr>
    <tr>
      <td><strong>GitHub Actions</strong></td>
      <td>Continuous Integration and Continuous Deployment (CI/CD)</td>
      <td>Automatically executes the test suite and runs determinism verification on every push, ensuring identical seeds produce identical output hashes.</td>
      <td><a href="https://github.com/features/actions">github.com/features/actions</a></td>
    </tr>
  </tbody>
</table>


***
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