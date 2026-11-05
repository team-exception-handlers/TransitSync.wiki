## Testing Strategy

Tests cover the complete core logic of the project. Python code is tested with `pytest`, with `Hypothesis` for property tests. Python code is tested by `Ruff`. TypeScript code is tested with `Jest`. Mocking isolates components from Supabase and the network.

| Test type | What it checks | Example |
|---|---|---|
| Unit | One function or class against hand-calculated expected values | `test_events_scheduled_out_of_order_are_processed_in_time_order` |
| Property (Hypothesis) | Rules that must hold for any input | `test_processing_order_never_goes_backwards` |
| Determinism | Same scenario and seed give byte-identical output | `test_same_scenario_and_seed_give_byte_identical_output` |
| Integration | Components working together | `test_smoke_run_with_no_control_strategy_writes_the_expected_log` |
| Data processing | GTFS extraction and walking-time fit | Planned |
| Front end | UI behaviour (Jest, Playwright) | Planned |

## PR Review Stategy

All pull requests to the main branch are required to be reviewed and approved by one of our team members (one who was not also an author on said PR).

## Continuous integration

We have set up [a CI pipeline](https://github.com/team-exception-handlers/TransitSync/blob/main/.github/workflows/ci.yml) using GitHub Actions. It automatically runs our tests and lints our code on each push and opened PR. Failing tests or failing the lint check is automatically flagged.

### Pipeline steps
- Create virtual environment and install dependencies
- `pytest -v --cov --cov-report=xml` (run tests with coverage, including the determinism test)
- `ruff check .` (lint, complexity and statement limits)
- `ruff format --check .` (formatting)
- SonarQube Scan
- Workflow file: [.github/workflows/ci.yml](https://github.com/team-exception-handlers/TransitSync/blob/main/.github/workflows/ci.yml) which was planned in [#11](https://github.com/Gur-Lal/TransitSync/issues/11)

### Frontend ci

#### Code:

```yaml
name: Frontend CI

on:
  push:
    paths:
      - "web/**"
      - ".github/workflows/web.yml"

  pull_request:
    paths:
      - "web/**"
      - ".github/workflows/web.yml"

jobs:
  frontend:
    name: Lint, Test, Typecheck, Build

    runs-on: ubuntu-latest

    defaults:
      run:
        working-directory: web

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "22"
          cache: npm
          cache-dependency-path: web/package-lock.json

      - name: Install dependencies
        run: npm ci

      - name: Run ESLint
        run: npm run lint

      - name: Run frontend tests
        run: npm test

      - name: Check TypeScript
        run: npm run typecheck

      - name: Build frontend
        run: npm run build
```