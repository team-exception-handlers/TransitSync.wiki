
<p>Tools marked <em>(planned)</em> are intended future additions that are not implemented yet. Tools marked <em>(not used)</em> were considered during design but are not part of the current implementation.</p>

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
      <td>Core backend language for simulation logic, optimization algorithms, and statistical analysis</td>
      <td>Provides a mature ecosystem for mathematical modeling, discrete-event simulation, numerical computation, and transit operations research.</td>
      <td><a href="https://www.python.org/">python.org</a> (v3.12+)</td>
    </tr>
    <tr>
      <td><strong>Python <code>heapq</code> (standard library)</strong></td>
      <td>Event queue and simulation clock for the discrete-event engine</td>
      <td>A small queue owned by the team gives a fixed, documented tie order and byte-identical replays, which are core requirements of the simulation engine. SimPy was considered; its process-based model would need additional wrapping to control event tie order and the event record format.</td>
      <td><a href="https://docs.python.org/3/library/heapq.html">docs.python.org/3/library/heapq</a> (Python 3.12+)</td>
    </tr>
    <tr>
      <td><strong>NumPy</strong></td>
      <td>Numerical computation, array operations, and random number generation for simulation runs</td>
      <td>Provides numerical arrays and seeded random-number generation. Its <code>SeedSequence</code> and <code>Generator</code> APIs support independent random streams and Common Random Numbers (CRN), allowing paired simulation runs to use corresponding random inputs.</td>
      <td><a href="https://numpy.org/">numpy.org</a> (v2.5.4)</td>
    </tr>
    <tr>
      <td><strong>Numba</strong></td>
      <td>Just-in-time (JIT) compilation of computationally intensive simulation calculations</td>
      <td>Compiles the train prediction calculation in the simulation control layer to improve performance for larger train sets. The Docker image warms up the compiled function during image creation and uses a writable cache for runtime compilation when needed.</td>
      <td><a href="https://numba.readthedocs.io/">numba.readthedocs.io</a> (v0.68.1)</td>
    </tr>
    <tr>
      <td><strong>SciPy</strong> <em>(planned)</em></td>
      <td>Scientific computing, statistical distributions, and parameter fitting</td>
      <td>Intended for future statistical analysis, including fitting probability distributions and Maximum Likelihood Estimation (MLE) for passenger walking and dwell-time models.</td>
      <td><a href="https://scipy.org/">scipy.org</a> (version not selected)</td>
    </tr>
    <tr>
      <td><strong>Pandas</strong> <em>(planned)</em></td>
      <td>Tabular data manipulation, time bucketing, and metric aggregation</td>
      <td>Intended to simplify grouping passenger records into time buckets, computing median and 95th-percentile metrics, and handling helped-versus-harmed passenger classifications.</td>
      <td><a href="https://pandas.pydata.org/">pandas.pydata.org</a> (version not selected)</td>
    </tr>

    <tr>
      <td rowspan="3"><strong>Backend API & Data Validation</strong></td>
      <td><strong>FastAPI</strong></td>
      <td>Backend REST API server</td>
      <td>Python web framework used to expose REST API endpoints for scenario configuration, simulation execution, and retrieval of simulation results. It also generates the API's OpenAPI schema.</td>
      <td><a href="https://fastapi.tiangolo.com/">fastapi.tiangolo.com</a> (v0.162.0)</td>
    </tr>
    <tr>
      <td><strong>Uvicorn</strong></td>
      <td>ASGI server for running the FastAPI backend</td>
      <td>Serves the FastAPI application and handles incoming HTTP requests. It is the server used by the backend Docker container.</td>
      <td><a href="https://www.uvicorn.org/">uvicorn.org</a> (v0.54.0)</td>
    </tr>
    <tr>
      <td><strong>Pydantic</strong></td>
      <td>Data validation and schema definition</td>
      <td>Defines typed request and response models and validates incoming simulation parameters before they are passed to the simulation engine. Invalid input is rejected through structured API validation errors.</td>
      <td><a href="https://docs.pydantic.dev/">docs.pydantic.dev</a> (v2.14.3)</td>
    </tr>

    <tr>
      <td rowspan="3"><strong>Frontend Framework & State</strong></td>
      <td><strong>React (with TypeScript)</strong></td>
      <td>Frontend web application framework</td>
      <td>Component-driven architecture with compile-time type safety, making it easier to manage complex simulation data, station models, passenger records, and playback controls.</td>
      <td><a href="https://react.dev/">react.dev</a> (v19.3.1)</td>
    </tr>
    <tr>
      <td><strong>Zustand</strong></td>
      <td>Frontend state management for simulation playback and controls</td>
      <td>Provides lightweight, boilerplate-free state management for shared simulation state, including playback controls, scrubbing, rewinding, and variable playback speeds across the application.</td>
      <td><a href="https://zustand-demo.pmnd.rs/">zustand-demo.pmnd.rs</a> (v5.0.16)</td>
    </tr>
    <tr>
      <td><strong>openapi-typescript</strong></td>
      <td>Generate TypeScript types from the backend API schema</td>
      <td>Generates frontend TypeScript definitions from FastAPI's OpenAPI schema, keeping API request and response types aligned with the backend without manually duplicating them.</td>
      <td><a href="https://openapi-ts.dev/">openapi-ts.dev</a> (v7.13.0)</td>
    </tr>

    <tr>
      <td rowspan="5"><strong>Visualization & Reporting</strong></td>
      <td><strong>Canvas 2D</strong></td>
      <td>Browser-native station map rendering</td>
      <td>The current station view draws platforms, corridors, trains, and up to 60 sampled passenger markers per selected connection from deterministic playback snapshots. ResizeObserver and aspect-preserving fit transforms adapt the map to its container; device-pixel-ratio scaling keeps it sharp. This replaces the original PixiJS/WebGL proposal without adding a rendering dependency.</td>
      <td>Browser CanvasRenderingContext2D API (no package dependency)</td>
    </tr>
    <tr>
      <td><strong>Recharts</strong></td>
      <td>Frontend charting and data visualization</td>
      <td>Renders the simulation's passenger-delay and holding-versus-no-holding comparison charts using React components, including axes, tooltips, legends, and reference markers.</td>
      <td><a href="https://recharts.org/">recharts.org</a> (v3.11.0)</td>
    </tr>
    <tr>
      <td><strong>D3.js</strong> <em>(not used)</em></td>
      <td>Alternative data-driven visualization library considered for chart rendering</td>
      <td>D3.js was considered for custom SVG and Canvas visualizations. Recharts was selected instead because it provides React-integrated chart components for the project's comparison and delay charts.</td>
      <td><a href="https://d3js.org/">d3js.org</a></td>
    </tr>
    <tr>
      <td><strong>PapaParse</strong> <em>(planned)</em></td>
      <td>Potential client-side CSV parsing and generation library</td>
      <td>Could support more advanced CSV parsing and data handling in future exports. The current CSV export functionality uses a custom serializer, so PapaParse is not currently required.</td>
      <td><a href="https://papaparse.com/">papaparse.com</a> (version not selected)</td>
    </tr>
    <tr>
      <td><strong>html2canvas</strong> <em>(planned)</em></td>
      <td>Client-side visual chart export</td>
      <td>Could capture rendered comparison charts and distribution graphs into image downloads directly from the user interface.</td>
      <td><a href="https://html2canvas.hertzen.com/">html2canvas.hertzen.com</a> (version not selected)</td>
    </tr>

    <tr>
      <td rowspan="4"><strong>Database & Persistence</strong></td>
      <td><strong>PostgreSQL (Supabase)</strong></td>
      <td>Relational database</td>
      <td>In use: STM and REM GTFS data are stored in Supabase (PostgreSQL), and the offline extraction scripts in <code>scripts/</code> read them to build the reference network JSON. Planned: storage for user-saved scenarios, parameter presets (peak/off-peak), and historical run manifests (seeds, code version, active operating rules). The application itself does not use a database yet.</td>
      <td><a href="https://supabase.com/">supabase.com</a> / <a href="https://www.postgresql.org/">postgresql.org</a> (managed PostgreSQL)</td>
    </tr>
    <tr>
      <td><strong>Psycopg</strong></td>
      <td>PostgreSQL database connectivity</td>
      <td>Provides Python database connectivity for the offline GTFS extraction scripts, allowing them to read STM and REM schedule data from the team's Supabase PostgreSQL database.</td>
      <td><a href="https://www.psycopg.org/psycopg3/">psycopg.org</a> (v3.3.6)</td>
    </tr>
    <tr>
      <td><strong>python-dotenv</strong></td>
      <td>Local environment configuration</td>
      <td>Loads local environment settings used by the offline Supabase extraction scripts, keeping database connection configuration outside the source code.</td>
      <td><a href="https://pypi.org/project/python-dotenv/">pypi.org/project/python-dotenv</a> (v1.2.4)</td>
    </tr>
    <tr>
      <td><strong>SQLAlchemy</strong> <em>(planned)</em></td>
      <td>Object-Relational Mapper (ORM)</td>
      <td>Could integrate PostgreSQL with future FastAPI persistence models, allowing typed database queries and structured schema migrations if application-level database storage is introduced.</td>
      <td><a href="https://www.sqlalchemy.org/">sqlalchemy.org</a> (version not selected)</td>
    </tr>

    <tr>
      <td rowspan="4"><strong>Testing & Verification</strong></td>
      <td><strong>Pytest, Hypothesis & pytest-cov</strong></td>
      <td>Backend unit, property-based testing, and test coverage</td>
      <td>Pytest runs the backend test suite, Hypothesis generates edge-case inputs for property-based testing, and pytest-cov measures test coverage. These tools help verify simulation behavior and ensure operating constraints, such as minimum headway gaps and maximum hold lengths, are respected.</td>
      <td><a href="https://docs.pytest.org/">pytest</a> (v9.1.1) / <a href="https://hypothesis.readthedocs.io/">Hypothesis</a> (v6.170.1) / <a href="https://pytest-cov.readthedocs.io/">pytest-cov</a> (v7.1.0)</td>
    </tr>
    <tr>
      <td><strong>Ruff</strong></td>
      <td>Python linting and formatting</td>
      <td>One fast tool replaces flake8, isort, and black, and enforces code-quality rules, including the project's configured complexity and function-length limits, in CI.</td>
      <td><a href="https://docs.astral.sh/ruff/">docs.astral.sh/ruff</a> (v0.17.1)</td>
    </tr>
    <tr>
      <td><strong>Vitest & React Testing Library</strong></td>
      <td>Frontend unit and component testing</td>
      <td>Vitest reuses the Vite build configuration, so TypeScript and JSX need no separate test transform. React Testing Library finds elements by role and label, testing components in ways that reflect how users and assistive technologies interact with the application.</td>
      <td><a href="https://vitest.dev/">vitest.dev</a> (v5.1.0) / <a href="https://testing-library.com/docs/react-testing-library/intro/">React Testing Library</a> (v16.3.3)</td>
    </tr>
    <tr>
      <td><strong>Playwright</strong> <em>(planned)</em></td>
      <td>End-to-end (E2E) and black-box UI testing</td>
      <td>Could automate browser workflows to verify playback controls, parameter inputs, scenario comparisons, and error-state handling from the user's perspective.</td>
      <td><a href="https://playwright.dev/">playwright.dev</a> (version not selected)</td>
    </tr>

    <tr>
      <td rowspan="2"><strong>Dependency Management & Security</strong></td>
      <td><strong>pip-tools</strong></td>
      <td>Python dependency locking and reproducible installation</td>
      <td>Compiles the direct dependencies in <code>requirements.txt</code> and their transitive dependencies into <code>requirements.lock</code>, including hashes. CI checks that the lockfile stays synchronized with the declared dependencies.</td>
      <td><a href="https://pip-tools.readthedocs.io/">pip-tools.readthedocs.io</a> (v7.6.2)</td>
    </tr>
    <tr>
      <td><strong>pip-audit & npm audit</strong></td>
      <td>Dependency vulnerability scanning</td>
      <td>Checks Python and frontend dependencies for known security vulnerabilities. The GitHub Actions security workflow audits the Python lockfiles and the frontend package lockfile on pushes, pull requests, and scheduled scans.</td>
      <td><a href="https://github.com/pypa/pip-audit">pip-audit</a> (v2.10.1) / <a href="https://docs.npmjs.com/cli/commands/npm-audit">npm audit</a> (npm command)</td>
    </tr>

    <tr>
      <td rowspan="2"><strong>DevOps & CI</strong></td>
      <td><strong>Docker & Docker Compose</strong></td>
      <td>Containerization and local environment orchestration</td>
      <td>Packages the backend and frontend into separate containers and provides a shared Docker Compose configuration for building, starting, and health-checking both services. This gives developers a consistent local environment.</td>
      <td><a href="https://www.docker.com/">docker.com</a> / <a href="https://docs.docker.com/compose/">Docker Compose</a></td>
    </tr>
    <tr>
      <td><strong>GitHub Actions</strong></td>
      <td>Continuous Integration (CI)</td>
      <td>Runs automated backend tests and coverage, Python linting and formatting, frontend tests, type checking and builds, dependency security scans, and Docker Compose smoke tests through workflows triggered by pushes, pull requests, and scheduled scans.</td>
      <td><a href="https://github.com/features/actions">github.com/features/actions</a></td>
    </tr>
  </tbody>
</table>
