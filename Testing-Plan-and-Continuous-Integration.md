## Testing strategy

Every task adds or updates tests. Python code is tested with pytest, with Hypothesis for property tests (a property test generates many random inputs and checks that a rule holds for all of them). Ruff checks Python style, complexity and formatting. TypeScript code is tested with Vitest and React Testing Library, and checked with ESLint and the TypeScript compiler. Supabase and the network are replaced by fixtures and mocks, so no test needs the live database.

| Test type | What it checks | Example |
|---|---|---|
| Unit | One function or class against hand-calculated expected values | `test_events_scheduled_out_of_order_are_processed_in_time_order` in [`tests/simulator/engine/test_event_queue.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/tests/simulator/engine/test_event_queue.py) |
| Property (Hypothesis) | Rules that must hold for any input | `test_processing_order_never_goes_backwards` in the same file |
| Determinism | The same scenario and seed give byte-identical output files | `test_same_scenario_and_seed_give_byte_identical_output` in [`tests/simulator/engine/test_runner.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/tests/simulator/engine/test_runner.py) |
| Integration | Components working together, up to a full API run | `test_smoke_run_with_no_control_strategy_writes_the_expected_log` in the same file |
| Data processing | GTFS extraction: service calendars, schedules and the committed network file | `test_full_trip_context_survives_trimming_to_first_modeled_visit` in [`tests/scripts/test_gtfs_schedule.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/tests/scripts/test_gtfs_schedule.py). The walking-time fit is planned for when field data exists |
| Repository rules | Every code file states its AI contribution in its first lines | [`tests/repo/test_ai_declarations.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/tests/repo/test_ai_declarations.py) |
| Front end | UI behaviour and component state (Vitest, React Testing Library) | [`web/tests/components/run-settings-panel.test.tsx`](https://github.com/team-exception-handlers/TransitSync/blob/main/web/tests/components/run-settings-panel.test.tsx) |
| Performance (opt-in) | Each target on the [Performance](Performance) page, one fresh process per request | [`tests/performance/test_targets.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/tests/performance/test_targets.py), run with `pytest -m performance -s` |
| Reference (opt-in) | API responses compared with copies captured from main | [`tests/api/test_response_baseline.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/tests/api/test_response_baseline.py), run with `pytest -m reference` |
| End to end | Full browser workflows (Playwright) | Planned |

The opt-in tests are slow, so `pyproject.toml` leaves them out of the normal `pytest` run and out of CI.

## Coverage

Coverage is the share of the code that the tests actually run. Both reports go to SonarQube Cloud on every CI run.

| Code | Tool | Metrics collected | Local run, 10 Dec 2026 (main, `4851051`) |
|---|---|---|---|
| Python: `simulator/`, `api/`, `scripts/` | pytest-cov (coverage.py), `pytest --cov` in CI, sent as `coverage.xml` | Statement (line) coverage | 96.99% of statements: 6,572 statements, 198 never run (`simulator/` 96.97%, `api/` 97.04%, `scripts/` 96.93%; 2,257 tests) |
| Front end: `web/src` | Vitest with `@vitest/coverage-v8`, `npm run test:coverage` in CI, sent as `web/coverage/lcov.info` | Statements, branches, functions and lines | 96.07% of statements, 88.82% of branches, 97.95% of functions and 97.27% of lines (696 tests) |

Not counted ([`sonar-project.properties`](https://github.com/team-exception-handlers/TransitSync/blob/main/sonar-project.properties)): the tests themselves, config files, `web/src/main.tsx`, the generated API types in `web/src/types/`, static assets and the benchmark script. Python branch coverage is not collected yet.

## Pull request review

Every pull request to main is approved by a team member who did not write it. The number of reviewers depends on the size of the change, counted as added plus changed lines of source code (tests, generated files, lock files and static files do not count):

| Changed lines | Minimum reviewers |
|---|---|
| 1 to 250 | 1 (2 if possible) |
| 251 to 400 | 2 |
| Over 400 | Split into smaller PRs, unless the extra lines are static files |

A review shows the code was examined: at least one specific technical comment, never only "LGTM" ([`code-workflow` skill](https://github.com/team-exception-handlers/TransitSync/blob/main/.claude/skills/code-workflow/SKILL.md), "Reviewing a PR"). PRs are merged with a merge commit, never squashed.

## Continuous integration

All workflows run on GitHub Actions. A failed check shows on the pull request.

| Workflow | Runs on | What it does |
|---|---|---|
| [Continuous Integration](https://github.com/team-exception-handlers/TransitSync/blob/main/.github/workflows/ci.yml) (`ci.yml`) | Every PR to main and every push to main | Installs the hashed requirements and checks that `requirements.txt` still matches `requirements.in`; runs pytest with coverage, including the determinism test; `ruff check .` (lint, complexity and statement limits) and `ruff format --check .`; the front-end tests with coverage; then the SonarQube Cloud scan with both coverage reports |
| [Frontend CI](https://github.com/team-exception-handlers/TransitSync/blob/main/.github/workflows/web.yml) (`web.yml`) | PRs and pushes that change `web/` | ESLint, Vitest, TypeScript check and production build |
| [Docker Compose CI](https://github.com/team-exception-handlers/TransitSync/blob/main/.github/workflows/docker.yml) (`docker.yml`) | PRs, and pushes to main, that change the images, requirements, `api/`, `simulator/`, `config/` or `web/` | Validates `docker-compose.yml`, builds and starts both containers, then checks the backend `/health` route and the front-end page |
| [Security scan](https://github.com/team-exception-handlers/TransitSync/blob/main/.github/workflows/security.yml) (`security.yml`) | Every PR to main, every push to main, Mondays at 8:00 (Montreal) and by hand | pip-audit on both requirements files and npm audit on the web packages (see [Security](Security)) |
| [Wiki edit log](https://github.com/team-exception-handlers/TransitSync/blob/main/.github/workflows/wiki-edit-log.yml) (`wiki-edit-log.yml`) | Every wiki edit | Posts who edited which page, with a link to that revision, on the "Wiki edit log" issue |

Dependabot ([`.github/dependabot.yml`](https://github.com/team-exception-handlers/TransitSync/blob/main/.github/dependabot.yml)) opens weekly PRs for Python, npm, Docker and GitHub Actions updates. These go through the same checks.

Running the determinism test in CI was planned in [#11](https://github.com/team-exception-handlers/TransitSync/issues/11).

AI acknowledgement: drafted with Claude, reviewed and edited by Priyesh
