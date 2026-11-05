
- [Sprint 1](#sprint-1)
- [Sprint 2](#sprint-2)

---

## Sprint 1

**Due:** October 6, 2026

### Overall summary

Sprint 1 set up the project foundations: the GitHub repository, project board, wiki and README, plus the submitted project proposal and license. We met with our stakeholder, a Concordia civil engineering professor, and got the stakeholder agreement signed. The team wrote the full first round of wiki documentation, covering project work (risks, budget, economic impact, personas, legal, ethics, diversity) and design and development (architecture and class diagrams, infrastructure, naming conventions, testing and CI, security, performance). The Sprint 2 backlog was created as GitHub issues.

### Velocity and contractor estimate

**Did we accomplish what we planned?** Yes. All planned tasks were completed by the October 6 deadline. They are tracked as 22 closed issues (#108 to #129) on the [Iteration 1 milestone](https://github.com/team-exception-handlers/TransitSync/milestone/1): 8 setup issues and 14 documentation issues.

**What slipped?** Nothing slipped from the Sprint 1 plan.

**Was anything done early?** The GitHub issues were created for Sprint 2 as well as Sprint 1 (#115), so the next sprint's backlog was ready before it started.

**Contractor estimate:** about 72.5 hours at a junior contractor rate of $50/h CAD, for a total of **$3,625**. Hours are estimated per task because time was not tracked this sprint.

| Area | Est. hours | Cost |
|---|---:|---:|
| Project setup and stakeholders (proposal, repo, wiki, README, issues, stakeholder meeting and agreement) | 25.5 | $1,275 |
| Project work documentation (summary, risks, economic, budget, personas, diversity, EULA, legal and ethical) | 24 | $1,200 |
| Design and development documentation (architecture, infrastructure, naming, testing and CI, security, performance) | 23 | $1,150 |
| **Total** | **72.5** | **$3,625** |

### Retrospective

Full board: [Sprint 1 retrospective](https://www.reetro.app/board/6ad0d8404566b2826f90636c/6ad0da294566b2826f906648)

**What went well?**
- Accountability: when someone committed to a task, they followed through.
- Planning was solid, and the task board was kept up to date.
- Reviewing each other's work worked well.
- Staying aligned through the group chat between meetings.

**What went wrong?**
- The overall project plan kept being reworked, which delayed getting into code.
- Meetings ran too long and lost focus.
- Roles were not always clear, so people sometimes worked in isolation.
- Too much time went into long email threads with secondary stakeholders.

**What improvements will we make?**
- Start implementing features at the beginning of the sprint, leaving time to refactor.
- Write tests alongside features instead of at the end.
- Hold shorter, more frequent meetings, and walk through user stories so everyone has context.
- Review PRs within a day, avoid last-minute merges, and pair up on harder tasks.

### Breakdown by individual

No GitHub release was created for Sprint 1. Its automatically generated release notes would contain two commits: the initial commit (@Gur-Lal) and the README (@MusmusIRQ). The rest of Sprint 1 was documentation, written on this wiki and tracked as issues on the [Iteration 1 milestone](https://github.com/team-exception-handlers/TransitSync/milestone/1).

| Member | Contribution | Issues |
|---|---|---|
| Gur | Created the GitHub repository and project (initial commit); co-wrote the project proposal and license. | #108, #109 |
| Priyesh | Co-wrote the project proposal and license; wrote the [Budget](Budget) and [Security](Security) pages; created the Sprint 1 and 2 GitHub issues with Ria. | #108, #115, #121, #128 |
| Samuel | Emailed the stakeholder contact; created the [Architecture](Architecture) page with the overall architecture and class diagrams; wrote [Infrastructure and Tools](Infrastructure-and-Tools); led getting the stakeholder agreement filled. | #110, #124, #125 |
| Mustafa | Wrote the README (commit e826472); created the GitHub wiki. | #111, #112 |
| Oussama | Wrote the project summary and the [Diversity Statement](Diversity-Statement). | #116, #123 |
| Amanda | Wrote the [Risks](Risks) and [Economic Impact](Economic-Impact) pages. | #117, #120 |
| Derek | Wrote [User Consent and License Agreement](User-Consent-and-License-Agreement) and [Legal and Ethical Issues](Legal-and-Ethical-Issues). | #118, #119 |
| Ria | Wrote the [Personas](Personas) and [Performance](Performance) pages; created the Sprint 1 and 2 GitHub issues with Priyesh. | #115, #122, #129 |
| Lucas | Wrote [Naming Conventions](Naming-Conventions). | #126 |
| Darcy | Wrote [Testing Plan and Continuous Integration](Testing-Plan-and-Continuous-Integration). | #127 |
| Everyone | Chose the stakeholder and met with them; got the stakeholder agreement filled. | #113, #114 |

---

## Sprint 2

**Due:** October 20, 2026

### Overall summary

Sprint 2 built the first working version of the simulation engine (US-1.1, US-1.2 and the start of US-1.3). The engine core is in place: event types and record schema, an event queue and simulation clock, and a runner that writes an event log and summary for each run. Around it, the team added seeded random streams with a run manifest and a determinism test in CI, GTFS network extraction and scenario validation, train dispatch with minimum gap and knock-on delay propagation, runtime and walking-time sampling, corridor queueing, passenger event recording and demand-based passenger generation. We also set up SonarQube in CI, a PR template and an `AI_USAGE.md` log, and code review caught two real bugs in AI-generated engine code before they were merged.

### Velocity and contractor estimate

**Did we accomplish what we planned?** Mostly. The [Iteration 2 milestone](https://github.com/team-exception-handlers/TransitSync/milestone/2) planned 20 engine task issues (69 estimated hours). 15 of them (49 h, 71%) were merged by the October 20 deadline across 11 pull requests (#101 to #107, #130 to #133). None of the three user stories (US-1.1, US-1.2 and US-1.5, 26 story points) is fully closed yet, because each still has at least one task outstanding.

**What slipped?**
- Passenger generation (#17, PR #135) merged about 10 hours after the deadline.
- The dwell time model (#22) was written on October 20 but merged on October 24 (PR #136).
- The network model (#97) merged on October 25 (PR #138).
- Disruption injection work for US-1.5 (#16, #26 to #29) was started on October 20 and merged on October 24 (PR #137).
- Pulsed transfer arrivals (#18) and boarding and alighting (#100) carried over to Sprint 3.

**Was anything done early?** CI with a SonarQube scan (PR #107) and the `CLAUDE.md` coding rules, PR template and `AI_USAGE.md` log (PR #101) were not on the Sprint 2 plan, and they are now used on every PR.

**Contractor estimate:** about 81 hours at a junior contractor rate of $50/h CAD, for a total of **$4,050**. Engine hours come from the estimates on each closed task issue, and the other rows are estimated per task because time was not tracked this sprint.

| Area | Est. hours | Cost |
|---|---:|---:|
| Simulation engine tasks (16 closed task issues, from their issue estimates) | 52 | $2,600 |
| Tooling and CI (project setup, `CLAUDE.md`, PR template, SonarQube CI) | 7 | $350 |
| Code review (11 PRs, about 80 review comments) | 8 | $400 |
| Documentation (Engine Core Developer Guide, Reading GTFS data, Mathematical Foundations, `AI_USAGE.md`, Sprint 1 wiki pages) | 14 | $700 |
| **Total** | **81** | **$4,050** |

### Retrospective

Full board: [Sprint 2 retrospective](https://www.reetro.app/board/6ad0d8404566b2826f90636c/6ade6c5712f5dacc151187a7)

**What went well?**
- Code reviews were real: they caught two bugs in AI-generated code (boarding during a hold was not counted, and a rerun could reuse an old output folder).
- AI use was logged honestly in `AI_USAGE.md`, including the mistakes found and how the fixes were checked.
- Determinism and seeded tests keep every run reproducible, which the simulator depends on.
- Commits and PRs were linked to their issue numbers, so the work traces back to the stories.

**What went wrong?**
- Nearly all the work landed at the end: 81 of the 83 commits made during the sprint landed in the last four days (October 17 to 20).
- Big PRs were opened the day before the deadline, which left reviewers little time and led to rushed "address review comments" commits.
- Lint and formatting fixes were left until the end, and `main` was merged into feature branches repeatedly at the last minute.
- Some PRs were too large; one covered three issues (#16, #27 and #28) at once.
- CI and tooling changes (SonarQube, requirements files) happened in the middle of the sprint.

**What improvements will we make?**
- Push small PRs early in the sprint, and write down at sprint planning which PRs depend on each other (the engine core had to merge before anyone else could build on it).
- Run `ruff` locally before pushing, and rebase early while conflicts are still small.
- Pair up, or sync briefly, when modules connect (passenger generation, the dwell model and delay propagation).
- Write more tests with hand-worked expected values, like the runner timeline test, so code is not tested against itself.
- Book a short standing check-in with our stakeholder instead of waiting on email replies.
- Start Release 1 prep (mockups, issues, retrospective) early instead of on the deadline night, and update the docs and wiki as we go.

### Refactoring Summary 
| Refactoring Type | Commit | Reason |
|---|---|---|
| Extract Method / Introduce Guard Clause | [Commit](https://github.com/team-exception-handlers/TransitSync/commit/de6343ff4eb7afb72bfb073e708e1e327289f7df) | SonarQube flagged a path traversal vulnerability: `--output-dir` reached `mkdir` unchecked, so `../../` could write anywhere on disk. A new method resolves the path and rejects anything outside `config/` before any folder is created. |
| Extract Method / Introduce Guard Clause | [Commit](https://github.com/team-exception-handlers/TransitSync/commit/83a6949a8e46c41c516f544e66a3ff892ab2f720) | SonarQube flagged a path traversal vulnerability: `--mapping` was read unchecked, so `../../` could read any file on the machine. A new method resolves the path and rejects anything outside `config/` before the file is opened. |
| Extract Method | [Commit](https://github.com/team-exception-handlers/TransitSync/commit/04e13d2edd6ad0009045af932ff2308858bdcaa8) | SonarQube flagged cognitive complexity 17 (limit 15). The function walked calendar rows and validated each row's dates and weekday flags in nested blocks. Moving the validation into its own method removes the deepest nesting. |
| Extract Method | [Commit](https://github.com/team-exception-handlers/TransitSync/commit/c016f6e9c5125bab760913262e9d4abf3daab3c2) | SonarQube flagged cognitive complexity 18 (limit 15). One loop validated each platform's stop and then walked its routes. Moving the stop validation into its own method removes nested branches. |
| Extract Method | [Commit](https://github.com/team-exception-handlers/TransitSync/commit/bfcb1e960b2e284a4bff5fe8646f761ddba3ac06) | SonarQube flagged cognitive complexity 18 (limit 15). The function mixed per-row `stop_times` checks with whole-trip rules. Moving the row checks into their own method removes nesting and separates the two concerns. |
| Extract Method | [Commit](https://github.com/team-exception-handlers/TransitSync/commit/842f2b17feba0e36815bd3505cd4fc88faca6880) | SonarQube flagged cognitive complexity 20 (limit 15). Two nested loops checked each mapping row and built a `Platform` in a try/except. Moving the row parsing into its own method removes the deepest nesting. |
| Extract Method | [Commit](https://github.com/team-exception-handlers/TransitSync/commit/ac180cd2c25a83bd60d01db04d3a379fa76a9a99) | SonarQube flagged cognitive complexity 16 (limit 15). The function validated the whole mapping and every platform of every feed in a nested loop. Moving the per-feed checks into their own method leaves each function handling one level. |
| Replace Conditional with Lookup Table | [Commit](https://github.com/team-exception-handlers/TransitSync/commit/5380316004170de3382082043d84e3a81c464d56) | SonarQube flagged cognitive complexity 17 (limit 15). A chain of `if kind == ...` blocks validated every field kind. Each kind now has its own small validator, picked from a lookup table, so a new kind needs only one function and one table entry. |
| Replace Error Log with Exception Log | [Commit](https://github.com/team-exception-handlers/TransitSync/commit/c00156adb71f266639aa8307ff37ebff0a029f75) | SonarQube flagged `log.error()` in an exception handler. A run-output write failure is unexpected, and the old call lost the traceback. `log.exception()` keeps it in the logs; the simulator logger doesn't print to users. |
| Extract Method | [Commit](https://github.com/team-exception-handlers/TransitSync/commit/d4b91cb1c5af1204cf2a9dd1599273f418fde4da) | SonarQube flagged cognitive complexity 16 (limit 15). One loop validated destination names, duplicates and fractions with compound conditions. Moving the name and fraction checks into small methods leaves the loop focused on building the distribution. |
| Extract Method / Move Method | [Commit](https://github.com/team-exception-handlers/TransitSync/commit/e41e42d92a130e16798c4596266019f0eb1abe0f) | SonarQube flagged cognitive complexity 16 (limit 15). The function repeated the stop-order loop from `__post_init__` and held unrelated delay checks. The order check is now one shared helper, and the delay checks have their own method. |

### Breakdown by individual

No GitHub release was created for Sprint 2. The table below covers the pull requests merged for the [Iteration 2 milestone](https://github.com/team-exception-handlers/TransitSync/milestone/2), including work that merged shortly after the deadline.

| Member | Contribution | Issues and PRs |
|---|---|---|
| Priyesh | Built the engine core: event types and record schema, event queue and simulation clock, and the simulation runner with an end-to-end smoke test. Set up the Python project tooling, `CLAUDE.md`, the PR template and `AI_USAGE.md`. Wrote the [Engine Core Developer Guide](Engine-Core-Developer-Guide) and [Reading GTFS data](Reading-GTFS-data) pages and updated [Mathematical Foundations](Mathematical-Foundations). | #96, #8, #99, PR #101, PR #102 |
| Ria | Added seed management and random stream separation, runtime and walking time sampling, run manifest recording and the determinism test in CI. Updated [Mathematical Foundations](Mathematical-Foundations). | #9, #13, #19, #10, #11, PR #104, PR #130, PR #132 |
| Mustafa | Added optional per-passenger event recording and the corridor throughput cap with queueing. Found the two AI-generated bugs during review of the engine core. Wrote the dwell time model (merged October 24). | #21, #20, #22, PR #103, PR #106, PR #136 |
| Lucas | Implemented the train entity and dispatch, the minimum gap constraint and knock-on delay propagation. | #12, #14, #15, PR #131 |
| Amanda | Extracted network topology and schedules from GTFS, added GTFS calendar selection and scenario configuration validation. Built the network model (merged October 25). | #88, #98, #97, PR #133, PR #138 |
| Oussama | Implemented the passenger entity, demand profiles and seeded passenger generation (merged October 21). | #17, PR #135 |
| Darcy | Added CI with a SonarQube scan. | PR #107 |
| Derek | Implemented terminal turnaround, line suspension and spacing perturbations (committed October 20, merged October 24 with PR #137). | #16, #27, #28 |
| Gur | Implemented delay injection and the preset disruption scenarios, and merged the disruption work (October 23 to 24, after the Sprint 2 deadline). | #26, #29, PR #137 |
| Samuel | Wrote the Sprint 1 wiki pages ([Sprint Summaries](Sprint-Summaries): overall summary, contractor estimate, breakdown by individual and retrospective) and sent the stakeholder a progress update. | #140, #141, #142, #143, #144 |

<p align="center">
<img width="640" height="480" alt="Iteration-2-burndown" src="https://github.com/user-attachments/assets/2053a33c-a504-443c-82b0-570f7718099e" />
</p>


