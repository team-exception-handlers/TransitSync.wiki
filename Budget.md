# Budget

The only cost the team has paid so far is Claude: each of the 11 members has a subscription at $32 CAD a month, $352 CAD a month for the team. Everything else runs on free plans or open data. This page lists every service with what its free plan allows, what it costs, what the team has actually paid, and what the next releases are expected to cost. The labour estimate is shown separately, from the [Sprint Summaries](Sprint-Summaries).

Terms used on this page:
- A *free tier* is the free plan of a paid service, with usage limits
- *Actual cost* is what the team has paid, as of 10 December 2026

## Services in use

| Item or service | Used for | Free tier or credits | Cost a month | Actual cost to 10 Dec 2026 |
|---|---|---|---:|---:|
| Claude subscriptions (Anthropic), one for each of the 11 members | AI coding assistant (Claude Code) for code, tests and documentation, declared in [`AI_USAGE.md`](https://github.com/team-exception-handlers/TransitSync/blob/main/AI_USAGE.md) | None | $352 CAD (11 x $32 CAD) | $1,056 CAD (October to December 2026) |
| GitHub | Repository, Actions (CI), Projects board, wiki and Dependabot | Free plan. Actions minutes are free for public repositories | $0 | $0 |
| SonarQube Cloud | Code quality scan in CI | Free plan: public projects with no size limit ([plans](https://docs.sonarsource.com/sonarqube-cloud/administering-sonarcloud/managing-subscription/subscription-plans)) | $0 | $0 |
| Supabase | PostgreSQL database with the extracted GTFS tables, read only by the extraction scripts | Free plan: 2 active projects, 500 MB database and 1 GB file storage per project, paused after 1 week of inactivity ([pricing](https://supabase.com/pricing)) | $0 | $0 |
| Docker Desktop and Docker Compose | Building and running the web and API containers on our laptops | Free for education and open-source use | $0 | $0 |
| Other AI tools (Copilot in VS Code, Gemini, ChatGPT) | Used by some members, declared in `AI_USAGE.md` | Used at no cost to the team | $0 | $0 |
| REM and STM schedule data (GTFS) | Timetables for the simulator | Open data under CC BY 4.0 | $0 | $0 |
| **Total** | | | **$352 CAD** | **$1,056 CAD** |

The months are counted from the first Claude-assisted commit, on 17 October 2026, for all 11 subscriptions. Firebase, which the Sprint 1 estimate planned for storage and sign-in, is not used: Supabase replaced it, and accounts are not built yet.

## Planned costs

| Item | When | Estimate | Notes |
|---|---|---:|---|
| Claude subscriptions | January to April 2027 (4 months) | $1,408 CAD | 11 members at $32 CAD a month, same plan until the final release |
| Hosted build of the API | Beta and final release (see [Deployment](Deployment)) | $25 USD a month | A full-day run needs about 490 MB of memory ([Performance](Performance)), and the API allows 4 runs at once, so plans with 512 MB are too small. Example: a 1 CPU, 2 GB plan on Render at $25 USD a month ([pricing](https://render.com/pricing)). The host is not chosen yet |
| Hosted build of the web front end | Same | $0 | A built React app is a set of static files, which many hosts serve on their free plans |
| Domain name | Only if the hosted build needs its own address | About $15 CAD a year | Estimate from Sprint 1. A host's free address is enough for testers |
| Field measurement supplies | Field pilots at the three stations ([#95](https://github.com/team-exception-handlers/TransitSync/issues/95)) | Up to $20 CAD | Estimate from Sprint 1. Nothing bought yet |

Expected total to the final release in April 2027: about $2,484 CAD ($1,056 paid, $1,408 for Claude, $20 for supplies), plus $25 USD for each month the hosted build runs.

## Labour (contractor estimate)

The team is not paid. Each sprint summary estimates what the work would cost if a junior contractor did it, at $50 CAD an hour.

| Sprint | Estimated hours | Estimated cost |
|---|---:|---:|
| Sprint 1 | 72.5 | $3,625 |
| Sprint 2 | 81 | $4,050 |
| Sprint 3 | 93.5 | $4,675 |
| Sprint 4 | 110.5 | $5,525 |
| Sprint 5 | 142 | $7,100 |
| **Total** | **499.5** | **$24,975** |

## How costs are managed

- Each member keeps the receipts for their own Claude subscription
- Free-plan usage is checked at the end of each iteration. If the Supabase database nears 500 MB, or the hosted build needs more memory, the team decides in a meeting before anything is paid
- This page is updated at the end of each iteration with the actual costs

AI acknowledgement: drafted with Claude, reviewed and edited by Priyesh
