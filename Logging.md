# Logging

TransitSync has two kinds of logs:

- **Diagnostic logs:** what the API, the simulator and the data scripts are doing, for debugging.
- **Run output logs:** what happened in each simulated run, in a structured format. These are what we analyse and what the front end plays back.

## Back end: Python `logging`

The API, the simulator and the scripts all use Python's standard [`logging`](https://docs.python.org/3/library/logging.html) module, through one logger per module:

```python
log = logging.getLogger(__name__)
```

Library code (`api/` and `simulator/`) never configures logging itself. It only creates loggers, so whoever runs it decides the level and format. That way the simulator logs the same way under the API, under pytest and in a script.

**Configuration**

| Where it runs | Configured by | Config |
|---|---|---|
| API (Docker and local) | [`config/logging.json`](https://github.com/team-exception-handlers/TransitSync/blob/main/config/logging.json), passed to Uvicorn with `--log-config`: INFO level for every logger, `time LEVEL logger: message` format, to stderr. Uvicorn's default config only set up its own loggers, so the `api.*` and `simulator.*` info lines were dropped until this was added. Comparison workers ([`api/run_pool.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/api/run_pool.py)) are spawned processes that never see Uvicorn's setup, so `_start_worker` loads the same file | [`Dockerfile`](https://github.com/team-exception-handlers/TransitSync/blob/main/Dockerfile) (`CMD [..., "--log-config", "config/logging.json"]`) and the local command in the [README](https://github.com/team-exception-handlers/TransitSync#option-b-run-locally-for-development). [`tests/api/test_logging_config.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/tests/api/test_logging_config.py) checks the config, and Docker Compose CI checks the backend container prints `starting API simulation` for a single run and for a `schedule_based` comparison (that line can only come from a worker, since the startup sensitivity runs use `no_control`). For debug messages, change `"level": "INFO"` under `root` to `"DEBUG"` in a local copy |
| GTFS extraction scripts | `configure_logging()`: INFO level, `LEVEL logger: message` format, to stderr | [`scripts/extraction_logging.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/scripts/extraction_logging.py) |
| Tests | pytest captures log output and shows it only when a test fails | [`pyproject.toml`](https://github.com/team-exception-handlers/TransitSync/blob/main/pyproject.toml) |

**What we log, and at which level**

| Level | Used for | Example |
|---|---|---|
| DEBUG | High-volume progress that is only useful when debugging | Simulation cache hits in [`api/simulation_run.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/api/simulation_run.py); how many events the clock processed in [`simulator/engine/event_queue.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/engine/event_queue.py) |
| INFO | Start and end of key operations | API run started (connection, strategy, preset and demand parameters) in [`api/simulation_run.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/api/simulation_run.py); run started and finished with seed and event counts in [`simulator/engine/runner.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/engine/runner.py); network built at API startup in [`simulator/network.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/network.py); extraction started and finished in [`scripts/extract_network.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/scripts/extract_network.py) |
| WARNING | Something went wrong but the run continues | A leftover output file could not be removed (`runner.py`) |
| ERROR | A failed operation, logged with the traceback (`log.exception`) | A simulation run that fails in the `/simulation/run` route ([`api/main.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/api/main.py)); run output that could not be written (`runner.py`); a failed Supabase read in [`scripts/supabase_schedule.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/scripts/supabase_schedule.py) |

**What we don't log**

- No secrets. The Supabase connection string comes from the `SUPABASE_DB_URL` environment variable and is never logged. When a Supabase read fails, the scripts log the feed and date, not the database error text, which could contain the host.
- No personal data. The simulator only has generated passengers, and the API has no user accounts.
- The API returns a generic `Simulation run failed` (HTTP 500) to the browser. The details and traceback only go to the server log.

## Run output logs (structured)

Every simulation run writes structured files. They are written so the same seed always gives byte-identical files (sorted keys, fixed float format, no wall-clock times or paths), which is how the determinism test compares runs.

| File | Contents | Code |
|---|---|---|
| `events.jsonl` | One JSON line per simulator event: train arrivals and departures, holds, passenger arrivals, corridor passages, boarding and alighting | [`simulator/engine/event_log.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/engine/event_log.py) |
| `decisions.jsonl` | The decision audit: one record per hold decision, with the observation it used, every candidate hold with its benefit and cost, the chosen hold and the reason, plus adaptive mode switches | [`simulator/control/decision_audit.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/control/decision_audit.py) |
| `summary.json` | Seed, duration, events processed and pending, skipped event types | [`simulator/engine/event_log.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/engine/event_log.py) |
| `manifest.json` | Scenario metadata and the configured disruption status for the run | [`simulator/engine/runner.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/engine/runner.py) builds it, [`event_log.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/engine/event_log.py) writes it |

The API reads `events.jsonl` and `decisions.jsonl` to build the station view, so what the user sees in playback is the same data as the logs.

## Front end

The front end does not use a logging library yet, and the code has no `console.log` calls. Errors are shown to the user instead:

- [`web/src/lib/simulation-api.ts`](https://github.com/team-exception-handlers/TransitSync/blob/main/web/src/lib/simulation-api.ts) turns 404, 422, 5xx and network failures into readable messages, and hides server error details.
- The run settings panel shows that message and keeps the previous run on screen ([`web/src/components/run-settings-panel.tsx`](https://github.com/team-exception-handlers/TransitSync/blob/main/web/src/components/run-settings-panel.tsx)).

Planned: add a small front-end logger for API failures once the app is deployed somewhere other than a developer's machine.
