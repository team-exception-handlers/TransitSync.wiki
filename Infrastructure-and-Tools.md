<p>Tools marked <em>(planned)</em> are part of the design but are not in the code yet. Tools marked <em>(not used)</em> were considered or appeared in an earlier target design but are not part of the current implementation.</p>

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
      <td rowspan="6"><strong>Simulation Engine & Math Logic (Backend)</strong></td>
      <td><strong>Python</strong></td>
      <td>Core backend language for the simulation engine, decision strategies, API, and data-extraction scripts</td>
      <td>Chosen over Java, C++, and JavaScript/TypeScript because the core work is numerical and simulation-heavy: Python integrates directly with NumPy and Numba, supports concise implementation of the event engine and decision strategies, and connects to FastAPI. Java offers strong performance but adds implementation overhead and has less direct fit with the Python numerical stack. C++ offers lower-level performance but increases development and maintenance complexity. JavaScript/TypeScript fits the browser UI, but is less suited to the numerical simulation core. The frontend remains React/TypeScript; Python is used for the backend and simulator.</td>
      <td><a href="https://www.python.org/">python.org</a> (v3.12+)</td>
    </tr>
    <tr>
      <td><strong>Python <code>heapq</code> (standard library)</strong></td>
      <td>Event queue and simulation clock for the discrete-event engine</td>
      <td>A small queue owned by the team provides explicit control over event ordering and a fixed, documented tie-breaking rule. Combined with deterministic random streams, this supports reproducible, byte-identical simulation replays, as required by US-1.1. SimPy was considered; its process-based model would need extra wrapping to control tie order and the event record format.</td>
      <td><a href="https://docs.python.org/3/library/heapq.html">docs.python.org/3/library/heapq</a> (Python 3.12+)</td>
    </tr>
    <tr>
      <td><strong>NumPy</strong></td>
      <td>Numerical computation, array operations, and random number generation</td>
      <td>Provides numerical arrays and seeded random-number generation for simulation runs. Its SeedSequence and Generator APIs support independent, reproducible random streams, which can be paired across scenarios to implement Common Random Numbers (CRN) variance reduction.</td>
      <td><a href="https://numpy.org/">numpy.org</a></td>
    </tr>
    <tr>
      <td><strong>SciPy</strong> <em>(planned)</em></td>
      <td>Scientific computing, probability distributions, and parameter fitting</td>
      <td>Intended for future statistical analysis, including probability distribution fitting and Maximum Likelihood Estimation (MLE) for passenger walking and dwell-time models.</td>
      <td><a href="https://scipy.org/">scipy.org</a></td>
    </tr>
    <tr>
      <td><strong>Numba</strong></td>
      <td>Just-in-time compilation of numerical Python functions</td>
      <td>Compiles the numeric train-prediction kernel in <code>simulator/control/compiled_prediction.py</code> with <code>@njit</code>. This accelerates repeated array-based calculations while keeping the surrounding simulator and model code in Python. Fast-math is disabled to preserve deterministic arithmetic.</td>
      <td><a href="https://numba.readthedocs.io/">numba.readthedocs.io</a> (0.68.1)</td>
    </tr>
    <tr>
      <td><strong>Pandas</strong> <em>(planned)</em></td>
      <td>Tabular data manipulation, time bucketing, and metric aggregation</td>
      <td>Intended for future post-run analysis. It will support grouping passenger records into time buckets, calculating median and 95th-percentile metrics, and classifying helped-versus-harmed passenger groups.</td>
      <td><a href="https://pandas.pydata.org/">pandas.pydata.org</a> (v2.2+)</td>
    </tr>
    <tr>
      <td rowspan="2"><strong>Backend API & Data Validation</strong></td>
      <td><strong>FastAPI</strong></td>
      <td>Backend REST API server</td>
      <td>Provides a Python framework for handling scenario configuration, simulation execution requests, and retrieval of simulation results through REST API endpoints. It also generates the API's OpenAPI schema.</td>
      <td><a href="https://fastapi.tiangolo.com/">fastapi.tiangolo.com</a> (v0.115+)</td>
    </tr>
    <tr>
      <td><strong>Pydantic</strong></td>
      <td>Data validation and schema definition</td>
      <td>Defines typed request and response models and validates incoming simulation parameters before they are passed to the simulation engine. Invalid inputs produce structured validation errors.</td>
      <td><a href="https://docs.pydantic.dev/">docs.pydantic.dev</a> (v2.9+)</td>
    </tr>
    <tr>
      <td rowspan="2"><strong>Frontend Framework & State</strong></td>
      <td><strong>React (with TypeScript)</strong></td>
      <td>Frontend web application framework</td>
      <td>Component-driven architecture with compile-time type safety; prevents state mismatches across complex passenger records, station models, and playback data.</td>
      <td><a href="https://react.dev/">react.dev</a> (v19)</td>
    </tr>
    <tr>
      <td><strong>Zustand</strong></td>
      <td>Frontend state management for simulation playback and controls</td>
      <td>Provides lightweight, boilerplate-free state management to synchronize the shared simulation clock, scrubbing, rewinding, and variable playback speeds (0.5x, 2x, 10x) across side-by-side views.</td>
      <td><a href="https://zustand-demo.pmnd.rs/">zustand-demo.pmnd.rs</a> (v5)</td>
    </tr>
    <tr>
      <td rowspan="5"><strong>Visualization & Reporting</strong></td>
      <td><strong>Canvas 2D</strong></td>
      <td>Browser-native station map rendering</td>
      <td>The current station view draws platforms, corridors, trains and up to 60 sampled passenger markers per selected connection from deterministic playback snapshots. ResizeObserver and aspect-preserving fit transforms adapt the map to its container; device-pixel-ratio scaling keeps it sharp. This replaces the original PixiJS/WebGL proposal without adding a rendering dependency.</td>
      <td>Browser CanvasRenderingContext2D API (no package dependency)</td>
    </tr>
    <tr>
      <td><strong>Recharts</strong></td>
      <td>React chart components for simulation results</td>
      <td>Used by the passenger-delay and holding-versus-no-holding comparison charts. It provides responsive line charts, numeric axes, tooltips, and reference markers while fitting the existing React/TypeScript component model.</td>
      <td><a href="https://recharts.org/">recharts.org</a> (3.11.0 in <code>web/package-lock.json</code>)</td>
    </tr>
    <tr>
      <td><strong>D3.js</strong> <em>(not used)</em></td>
      <td>Data-driven visualization library</td>
      <td>Not used. The current charts are implemented with Recharts. D3's lower-level SVG/Canvas primitives would provide more control, but would require more chart layout, axes, tooltip, and responsive behaviour to be implemented and maintained by the team.</td>
      <td><a href="https://d3js.org/">d3js.org</a> (v7+)</td>
    </tr>
    <tr>
      <td><strong>PapaParse</strong> <em>(not used)</em></td>
      <td>Client-side CSV generation and parsing</td>
      <td>Not used. The current export flow builds CSV output from data already held by the frontend; the project does not need PapaParse's broader CSV parsing features.</td>
      <td><a href="https://papaparse.com/">papaparse.com</a> (v5.4+)</td>
    </tr>
    <tr>
      <td><strong>html2canvas</strong> <em>(not used)</em></td>
      <td>Client-side visual chart export</td>
      <td>Not used. The current implementation does not depend on rasterizing DOM elements for chart export; adding it would introduce another rendering dependency and browser-capture edge cases.</td>
      <td><a href="https://html2canvas.hertzen.com/">html2canvas.hertzen.com</a> (v1.4+)</td>
    </tr>
    <tr>
      <td rowspan="2"><strong>Database & Persistence</strong></td>
      <td><strong>PostgreSQL (Supabase)</strong></td>
      <td>Relational database</td>
      <td>In use: the STM and REM GTFS feeds are stored in Supabase (PostgreSQL), and the offline extraction scripts in <code>scripts/</code> read them with psycopg to build the reference network JSON. Planned: storage for user-saved scenarios, parameter presets (peak/off-peak), and historical run manifests (seeds, code version, active operating rules). The app itself does not use a database yet.</td>
      <td><a href="https://www.postgresql.org/">postgresql.org</a> (v16+)</td>
    </tr>
    <tr>
      <td><strong>SQLAlchemy</strong> <em>(not used)</em></td>
      <td>Object-Relational Mapper (ORM)</td>
      <td>Not used. The application does not currently persist scenarios or run manifests through an ORM. The GTFS extraction scripts access Supabase PostgreSQL directly with psycopg; adding SQLAlchemy would introduce an unused persistence layer.</td>
      <td><a href="https://www.sqlalchemy.org/">sqlalchemy.org</a> (v2.0+)</td>
    </tr>
    <tr>
      <td rowspan="4"><strong>Testing & Verification</strong></td>
      <td><strong>Pytest & Hypothesis</strong></td>
      <td>Backend unit and property-based testing framework</td>
      <td>Hypothesis generates edge-case inputs for property-based tests, helping verify that simulation rules and operating constraints, such as minimum headway gaps and maximum hold lengths, are respected.</td>
      <td><a href="https://docs.pytest.org/">pytest.org</a> / <a href="https://hypothesis.readthedocs.io/">hypothesis.readthedocs.io</a></td>
    </tr>
    <tr>
      <td><strong>Ruff</strong></td>
      <td>Python linting and formatting</td>
      <td>One fast tool replaces flake8, isort and black, and enforces the rubric limits on complexity (15) and statements per function (50) in CI.</td>
      <td><a href="https://docs.astral.sh/ruff/">docs.astral.sh/ruff</a> (v0.17.1)</td>
    </tr>
    <tr>
      <td><strong>Vitest & React Testing Library</strong></td>
      <td>Front end unit and component testing</td>
      <td>Vitest reuses the Vite build config, so TypeScript and JSX need no separate test transform. Testing Library finds elements by role and label, the way a user or screen reader would.</td>
      <td><a href="https://vitest.dev/">vitest.dev</a> (v5.1) / <a href="https://testing-library.com/docs/react-testing-library/intro/">testing-library.com</a></td>
    </tr>
    <tr>
      <td><strong>Playwright</strong> <em>(planned)</em></td>
      <td>End-to-end (E2E) and blackbox UI testing</td>
      <td>Automates browser workflows to verify playback controls, parameter inputs, scenario comparisons, and error state handling.</td>
      <td><a href="https://playwright.dev/">playwright.dev</a> (v1.47+)</td>
    </tr>
    <tr>
      <td rowspan="2"><strong>DevOps & CI/CD</strong></td>
      <td><strong>Docker & Docker Compose</strong></td>
      <td>Containerization and local environment orchestration</td>
      <td>Packages the backend (simulation engine and API) and frontend into separate containers, providing consistent runtime environments and simplifying local development and testing.</td>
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
