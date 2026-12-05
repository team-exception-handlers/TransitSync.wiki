# Deployment

TransitSync has no hosted deployment yet. Every release so far has run on a laptop with Docker Compose, and GitHub Actions builds and checks the same containers on every pull request. This page shows where each part runs, what we assume about our users at each release stage and how we test it, how a release is deployed, checked and rolled back, and a record of every deployment.

Terms used on this page:
- **Container:** an isolated process that runs from an image, with its own files and network port
- **Image:** a packaged copy of an application and everything it needs to run, built from a `Dockerfile`
- **Docker Compose:** a tool that starts several containers together from one file (`docker-compose.yml`)
- **Digest:** a fingerprint (SHA-256) of an exact image, so a rebuild always uses the same base image
- **Health check:** a small request a container answers to show it is working
- **Rollback:** going back to the previous working release when a new one fails

## Deployment diagram

```mermaid
flowchart LR
    subgraph Laptop ["Developer or demo laptop (Docker Compose)"]
        BROWSER["Web browser"]
        subgraph FE ["frontend container<br/>nginx-unprivileged 1.29.2, user nginx"]
            NGINX["Built React app<br/>port 8080"]
        end
        subgraph BE ["backend container<br/>python 3.12.13-slim, user app"]
            API["Uvicorn + FastAPI<br/>port 8000"]
            SIM["Simulator<br/>(same process)"]
            CFG["config/ baked into the image<br/>reference network, station layouts,<br/>scenarios"]
            API --> SIM --> CFG
        end
        BROWSER -->|"localhost:5173 to 8080"| NGINX
        BROWSER -->|"HTTP / JSON, localhost:8000<br/>(front end built with VITE_API_URL)"| API
    end

    subgraph Offline ["Offline data pipeline (run by a team member)"]
        SCRIPTS["scripts/extract_network.py"]
        SUPA[("Supabase PostgreSQL<br/>gtfs schema")]
        REF["config/reference_network/<br/>network.json"]
        SCRIPTS -->|"read-only, TLS verify-full"| SUPA
        SCRIPTS -->|"writes"| REF
    end

    subgraph GitHub ["GitHub (cloud)"]
        REPO["Repository and wiki"]
        CI["GitHub Actions<br/>ci.yml, web.yml, docker.yml"]
        SONAR["SonarQube Cloud"]
        REPO --> CI --> SONAR
    end

    REF -.->|"committed"| REPO
    REPO -.->|"git clone, then<br/>docker compose up --build"| Laptop
```

The app never connects to Supabase. The extraction scripts read the GTFS feeds once and commit the result to `config/`, which is copied into the backend image. A running simulation only reads those files.

## Infrastructure

| Part | Where it runs | How it is configured |
|---|---|---|
| Front end | `frontend` container, built by [`web/Dockerfile`](https://github.com/team-exception-handlers/TransitSync/blob/main/web/Dockerfile): a Node 22.22.2 build stage, then nginx-unprivileged 1.29.2, both pinned by digest. Runs as user `nginx` (uid 101) on port 8080, mapped to 5173 on the laptop | Dependencies installed with `npm ci --ignore-scripts` from `web/package-lock.json`. The image is built without `VITE_API_URL`, so on its own it only replays the bundled sample runs (see the limitation below) |
| API and simulator | `backend` container, built by [`Dockerfile`](https://github.com/team-exception-handlers/TransitSync/blob/main/Dockerfile): python 3.12.13-slim pinned by digest. Runs as user `app` with Uvicorn on port 8000 | Python packages installed from `requirements.txt` (generated from `requirements.in`) with `--require-hashes` and wheels only. `TRANSITSYNC_CORS_ORIGINS` sets the allowed browser origins (default `http://localhost:5173`). The Numba cache is in `/var/cache/numba`, owned by `app` and filled during the build |
| Static data | Inside the backend image (`config/`) | Committed to the repository. No database is used at run time |
| GTFS database | Supabase (hosted PostgreSQL), `gtfs` schema | Only the extraction scripts connect, with `SUPABASE_DB_URL` and `SUPABASE_SSL_ROOT_CERT` from a git-ignored `.env`. The connection is read-only, verifies TLS (`verify-full`) and has a 15 s statement timeout |
| Health checks | Docker Compose ([`docker-compose.yml`](https://github.com/team-exception-handlers/TransitSync/blob/main/docker-compose.yml)) | Every 30 s: the backend must answer `GET /health`, the front end must serve its page |
| Continuous integration | GitHub Actions, `ubuntu-latest` runners | [`ci.yml`](https://github.com/team-exception-handlers/TransitSync/blob/main/.github/workflows/ci.yml): pytest with coverage, Ruff lint and format, lock file check, Vitest with coverage, SonarQube scan. [`web.yml`](https://github.com/team-exception-handlers/TransitSync/blob/main/.github/workflows/web.yml): ESLint, Vitest, type check, production build. [`docker.yml`](https://github.com/team-exception-handlers/TransitSync/blob/main/.github/workflows/docker.yml): builds both images, starts them and checks `/health` and the page. The SonarQube token is an Actions secret |
| Code quality | SonarQube Cloud, project `team-exception-handlers_TransitSync` | Scans every pull request; results are shown on the pull request |

**Limitation of the current setup.** The front end reads the API address at build time, and `web/Dockerfile` does not pass one in. With Docker Compose alone, the browser replays the bundled sample runs and **Run scenario** is disabled. Live simulations run with the backend in Docker and the front end started with Vite, as in Option B of the [README](https://github.com/team-exception-handlers/TransitSync#option-b-run-locally-for-development). A `VITE_API_URL` build argument is needed before the hosted build (see the deployment plan).

## User assumptions and hypotheses

Before each release stage we write down what we assume about our users and how that stage will test it. The results decide what the next stage changes. Full notes from each session are on [Stakeholder and User Feedback](Stakeholder-and-User-Feedback), and every piece of feedback has its own issue.

### Tested at the stakeholder demo and the family and friends test

| # | Assumption | How it was tested | Result | What changed |
|---|---|---|---|---|
| H1 | A transit planner can follow why a train was held from the playback and the decision view, without the model being explained first | Stakeholder demo with Dr. Luis Amador Jimenez (Nov 13, 2026); five students outside the team (Nov 14 and 15, 2026) | Partly confirmed. The stakeholder thought the tool could help city planners, and the students found seeing why a train was held "satisfying, like watching a replay". But the students did not know what the dots were, what "headway" meant or what each strategy did | Legend ([#378](https://github.com/team-exception-handlers/TransitSync/issues/378)), plain-language terms ([#379](https://github.com/team-exception-handlers/TransitSync/issues/379)) and one-line strategy descriptions ([#385](https://github.com/team-exception-handlers/TransitSync/issues/385)) planned for Release 2 |
| H2 | The default operating limits (300 s maximum hold) look realistic to an expert | Stakeholder demo | Rejected. A 300 s hold on the metro "makes no sense", and trains need a full-stop safety clearance | Realistic hold limit ([#366](https://github.com/team-exception-handlers/TransitSync/issues/366)) and a warning that limits are illustrative ([#367](https://github.com/team-exception-handlers/TransitSync/issues/367)). Mandatory clearance waits were added to connection protection in [#433](https://github.com/team-exception-handlers/TransitSync/pull/433) ([#206](https://github.com/team-exception-handlers/TransitSync/issues/206)) |
| H3 | A schematic station map is enough to support a decision | Stakeholder demo | Rejected. The map should be geometrically representative or clearly labelled as a schematic, and real stations have level changes | Schematic label ([#368](https://github.com/team-exception-handlers/TransitSync/issues/368)) and real geometry ([#369](https://github.com/team-exception-handlers/TransitSync/issues/369)) |
| H4 | Three Montréal interchanges are the right scope for the first users | Stakeholder demo | Challenged. He asked for a tool flexible enough for other networks, showing Ottawa as an example | Support for other networks ([#376](https://github.com/team-exception-handlers/TransitSync/issues/376)) planned for the final release |
| H5 | A first-time user can start the tool locally with one command | Both sessions ran on a team member's laptop | Confirmed for setup ("easier than expected"). But a team member had to be present every time, so a hosted build is needed before outside users can try it alone | Hosted build added to the full release stage below |
| H6 | The station view alone tells a user which strategy is better | Five students | Rejected. Two testers could not tell who "wins" and asked for a headline number and a summary page | Compare and Results screens built in Iteration 5 ([#230](https://github.com/team-exception-handlers/TransitSync/issues/230), [#232](https://github.com/team-exception-handlers/TransitSync/issues/232), [#286](https://github.com/team-exception-handlers/TransitSync/issues/286)); a summary with a headline result ([#383](https://github.com/team-exception-handlers/TransitSync/issues/383)) planned for Release 2 |
| H7 | The layout stays usable while settings change | Five students | Rejected (bug). Switching the strategy resized the view and hid the strategy selector | Bug [#380](https://github.com/team-exception-handlers/TransitSync/issues/380) |

### To be tested at the next stages

| # | Assumption | How it will be tested | Measure | Stage |
|---|---|---|---|---|
| H8 | Planners trust a result more when every input shows where it came from and how reliable it is | Guided session using the Sources screen and provenance badges (US-7.1 [#309](https://github.com/team-exception-handlers/TransitSync/issues/309), US-7.2 [#318](https://github.com/team-exception-handlers/TransitSync/issues/318)) | Each participant can name the source and confidence label of three inputs without help | Alpha |
| H9 | With strategy descriptions and a headline result, a first-time user can pick the better strategy for a "bad day" scenario | Same task for every participant: pick a connection, run the bad-day preset ([#386](https://github.com/team-exception-handlers/TransitSync/issues/386)), compare two strategies | At least 4 of 5 participants choose the strategy with the lower total delay within 5 minutes | Alpha, repeated at beta |
| H10 | A hosted build lets people try the tool without a team member present | Send the link to testers and ask them to complete the H9 task alone | Number of completed sessions with no team member present; issues opened from them | Beta |
| H2 (recheck) | The revised hold limit and clearance model look realistic to an expert | Show the same scenario to Dr. Amador Jimenez after [#366](https://github.com/team-exception-handlers/TransitSync/issues/366) | He agrees the limits are plausible, or names the value to use | Alpha |

## Release strategy

| Stage | Intended audience | Entry criteria | Hypotheses | Date or status |
|---|---|---|---|---|
| Stakeholder signoff | Dr. Luis Amador Jimenez (Concordia, transportation systems) | Release 1 stories run end to end on a laptop; CI green on `main` | H1 to H5 | Done: in-person demo on November 13, 2026 (EV 6.159). Signoff on the individual stories is still to be recorded |
| Family and friends | Five students outside the team; one rides the REM every day | Same Release 1 build, on a team member's laptop | H1, H5, H6, H7 | Done: November 14 and 15, 2026 (run by Amanda) |
| Alpha | Dr. Amador Jimenez again, plus transit-planning contacts he or our secondary contacts introduce | `Release_2` tag; the demo issues from Release 1 fixed ([#366](https://github.com/team-exception-handlers/TransitSync/issues/366), [#367](https://github.com/team-exception-handlers/TransitSync/issues/367), [#368](https://github.com/team-exception-handlers/TransitSync/issues/368), [#380](https://github.com/team-exception-handlers/TransitSync/issues/380)); all CI workflows green | H2 recheck, H8, H9 | Planned: Release 2, February 2027 |
| Beta | The five students again plus new testers | Hosted build reachable from a link; API run limits in place (see [Security](Security)); alpha feedback triaged into issues | H9, H10 | Planned: between Release 2 and the final release |
| Full release | Transit planners (the primary persona), and the government trade contact the stakeholder gave us | Final release tag; hosted build; data sources and the "research output, not operating advice" notice shown in the app | All | Planned: April 2027 |

## Deployment plan

### Deploy a release

1. **Freeze.** All pull requests for the release are merged, and Continuous Integration, Frontend CI and Docker Compose CI are green on `main`
2. **Tag.** Tag the release commit (`git tag Release_N <commit>`, then `git push origin Release_N`) and publish its GitHub release notes
3. **Build and start.** On the demo machine: `git fetch --tags`, `git checkout Release_N`, then `docker compose up --build --detach --wait`. The base images are pinned by digest and the Python packages by hash, so the same tag always builds the same environment
4. **Check.** All of these must pass:
   - `curl http://localhost:8000/health` returns `{"status":"ok"}`
   - <http://localhost:5173> serves the page (`<div id="root">`)
   - a smoke run, `POST /simulation/run` with `{"connection_id": "mcgill-rem-green", "strategy": "no_control"}`, returns 200
   - the demo steps of every story in the release work in the browser
5. **Record.** Add a row to the deployment record below, with the date, tag and commit, environment and result

### Roll back

1. `docker compose down`
2. `git checkout Release_<N-1>` (the previous tag), then `docker compose up --build --detach --wait`
3. Repeat the checks in step 4 above
4. Record the rollback in the deployment record and open a bug issue for the failure

### Before the hosted build

- Add a `VITE_API_URL` build argument to `web/Dockerfile`, so the front end in the container can reach the API
- Set `TRANSITSYNC_CORS_ORIGINS` to the hosted site's origin only
- Choose the host and add it, with its cost, to the [Budget](Budget) page

## Deployment record

| Date | Version or commit | Environment | Result | Notes |
|---|---|---|---|---|
| 2026-11-13 | Release 1 code with a 30 s placeholder metro dwell (branch `fix/metro-stop-dwell`) | Team laptop, run locally for an in-person demo (EV 6.159) | Demo completed | Stakeholder demo. `main` gave metro stops a 0 s dwell at the time, so trains vanished on arrival; the proper fix merged later in [#343](https://github.com/team-exception-handlers/TransitSync/pull/343) |
| 2026-11-14 to 15 | Release 1 build, same local setup as the stakeholder demo | Amanda's laptop | All five sessions completed | Family and friends test; feedback in [#378](https://github.com/team-exception-handlers/TransitSync/issues/378) to [#386](https://github.com/team-exception-handlers/TransitSync/issues/386) |
| 2026-11-17 | `Release_1` tag, commit [`d656344`](https://github.com/team-exception-handlers/TransitSync/commit/d656344b56391dd3adc6220786644aa85a84a290) | GitHub Actions, and local Docker Compose | Success | [Continuous Integration](https://github.com/team-exception-handlers/TransitSync/actions/runs/44191682981) and [Frontend CI](https://github.com/team-exception-handlers/TransitSync/actions/runs/44208872308) passed on `d656344`. [Docker Compose CI](https://github.com/team-exception-handlers/TransitSync/actions/runs/44189750078) passed on `1015e10`, the last container change before the tag; only the README and the wiki log workflow changed after it. No hosted deployment |

AI acknowledgement: drafted with Claude (Claude Code) from the repository, the CI history and the Stakeholder and User Feedback page; reviewed and edited by the team.
