
- [Sprint 1](#sprint-1)
- [Sprint 2](#sprint-2)
- [Sprint 3](#sprint-3)
- [Sprint 4](#sprint-4)
- [Sprint 5](#sprint-5)
- [Sprint 6](#sprint-6)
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

`No burndown chart is included for Sprint 1: its tasks were tracked in a shared spreadsheet during the sprint and only logged as GitHub issues afterwards (October 18), so the issue dates don't reflect when the work was done. No user stories were complete. `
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
---

## Sprint 3

**Due:** November 3, 2026

### Overall summary

Sprint 3 built most of the decision engine (Epic 2) and the first version of the web app. On the engine side, the team added the controller interface and observation builder, a strategy registry with no-control, schedule-based holding and headway regulation strategies, the break-even calculation with expected arrivals, hold length search and a decision audit, and an operating rules layer that clamps or refuses holds, enforces the one-hop constraint and checks the run for rule violations afterwards. Pulsed transfer arrivals were also finished. On the front end, we set up the React app shell with mock playback data, connection selection, play, pause and rewind controls, and playback speed, and added front-end and lint checks to CI. We also cleared the SonarQube issues left over from Iteration 2 and added a 500-line PR limit and SonarQube rules to our Claude coding instructions.

### Velocity and contractor estimate

**Did we accomplish what we planned?** Mostly. The [Iteration 3 milestone](https://github.com/team-exception-handlers/TransitSync/milestone/3) planned 15 task issues (38 estimated hours). 12 of them (31 h, 82%) were merged by the November 3 deadline across 17 pull requests (#139, #145 to #149, #154, #155, #162 to #170). Three of the four user stories on the milestone are now closed: US-1.3 (#5), US-2.2 (#32) and US-2.3 (#33), 26 of 34 story points. US-2.4 (#34) still has one task open.

**What slipped?**
- The station map, passenger markers and movement animation (#69 to #71, 7 h) were committed on November 4 and merged on November 8 (PRs #171 to #173).
- Most of the work still landed at the end: 11 of the 17 PRs were merged on November 2 and 3, the last one at 9:40 pm on deadline day.
- US-2.4 (#34) stays open with 4 of its 5 tasks done.

**Was anything done early?** Several Release 1 tasks were finished in this sprint: connection selection, play, pause and rewind controls, and playback speed (#75, #76, #80 to #87, PR #166), the web app shell (#152, PR #164) and strategy selection in the scenario config (#45, PR #148). The decision engine tasks for expected arrivals, break-even, hold length search and decision audit (#41 to #44) were also done in this sprint, though they are tracked outside the milestone.

**Contractor estimate:** about 93.5 hours at a junior contractor rate of $50/h CAD, for a total of **$4,675**. Engine and UI hours come from the estimates on each closed task issue. The other rows are estimated per task because time was not tracked this sprint.

| Area | Est. hours | Cost |
|---|---:|---:|
| Decision engine and simulation tasks (controller, strategies, break-even, hold search, audit, operating rules, pulsed transfers) | 45 | $2,250 |
| Web app tasks (app shell, mock data, connection selection, playback and speed controls) | 19.5 | $975 |
| SonarQube cleanup from Iteration 2 (PR #139) | 6 | $300 |
| Tooling and CI (Claude coding rules and SonarQube skill, front-end and lint checks in CI) | 4 | $200 |
| Code review (17 PRs, more than 50 review comments) | 9 | $450 |
| Documentation (Sprint 2 wiki pages, Release 1 mockups, `AI_USAGE.md`, PR docs) | 10 | $500 |
| **Total** | **93.5** | **$4,675** |

### Retrospective

Full board: [Iteration 3 retrospective](https://www.reetro.app/board/6ad0d8404566b2826f90636c/6af3dc9d5b356f952294aca4)

**What went well?**
- Reviewers ran the code and tried edge cases, which caught real bugs: a McGill to McGill trip slipping through with a trailing space (#135), trains piling onto one platform during a suspension (#137), and a delay preset that never fired because it targeted the wrong train ID (#137).
- Review comments were fixed quickly, usually with a regression test added for the case.
- Small, focused PRs like the controller interface, strategy registry and observation builder (#147 to #149) were easy to review.
- `AI_USAGE.md` was kept up to date, and reviewers pointed it out when a row was missing (#149).
- Last sprint's SonarQube issues were cleared (#139), and those lessons went into the Claude coding rules (#146).

**What went wrong?**
- Work still bunched up at the end: 11 of 17 PRs merged in the last two days.
- Some PRs went well over the 500-line limit (#166), and #134 tried to do too much at once and was closed.
- The same NumPy integer validation bug came up in review on three PRs (#136, #154, #167).
- Hard-coded IDs didn't match the real data (the McGill delay preset in #137 and #138).
- #149 was built on #148 before it merged, so its diff was hard to review.
- Personal working notes were committed to the repo (#166), and some PR descriptions were already out of date.
- The UI foundation (#164) was merged without tests.

**What improvements will we make?**
- Open PRs earlier in the sprint and keep them under 500 lines.
- Use one shared helper for number validation instead of fixing the same bug in each PR.
- Write front-end tests together with the UI code.
- Share code reviews across more people. Most line-by-line reviews this sprint were done by one person.
- Say in the PR description when a PR depends on another one that isn't merged yet.

### Refactoring Summary
| Refactoring Type | Commit | Reason |
|---|---|---|
| Move Method / Remove Dead Code | [Commit](https://github.com/team-exception-handlers/TransitSync/commit/01e26f6f9d82ed4aefcbf6c2a11cba2eee328842) | Review found that the operating rules were never called, and that the `duration` and `hold_s` fallbacks could never happen because `HoldAction` only has `duration_s`. The rules moved into an `OperatingRulesEnforcer` that implements the existing `ConstraintEnforcer` protocol, so the decision pipeline uses them, and the dead fallbacks were removed. |
| Replace Magic Literal with Constant | [Commit](https://github.com/team-exception-handlers/TransitSync/commit/313147651624e0a12977523ce64c9a621d685e80) | `"rem"` was hard-coded in three places, so a spelling change in the config would break every station complex with an unclear error. It is now one `REM_LINE_ID` constant, and the error names the expected ID and the IDs that were found. |
| Introduce Guard Clause | [Commit](https://github.com/team-exception-handlers/TransitSync/commit/387a42fa6c89e06209cf840e9d291834faffa6ee) | The observation snapshot only blocked some mutable types, so a `deque` could slip in and let a strategy change the simulator's state. The snapshot now checks that its three collections are tuples. |

### Breakdown by individual

No GitHub release was created for Sprint 3. The table below covers the pull requests merged for the [Iteration 3 milestone](https://github.com/team-exception-handlers/TransitSync/milestone/3), including work that merged shortly after the deadline.

| Member | Contribution | Issues and PRs |
|---|---|---|
| Priyesh | Built the controller interface, the observation builder, strategy registration and selection, and the no-control strategy, and connected the decision pipeline to train departures. Cleared the Iteration 2 SonarQube issues and added the SonarQube, PR size and design pattern rules to the Claude instructions. Did most of the code reviews. | #37, #38, #45, #46, #49, PR #139, PR #146, PR #147, PR #148, PR #149 |
| Darcy | Implemented expected arrivals with walking CDFs, the break-even function, hold length search and decision audit recording. | #41, #42, #43, #44, PR #154, PR #155 |
| Amanda | Implemented schedule-based holding and headway regulation. | #47, #48, PR #162, PR #167 |
| Ria | Added configurable operating rules, the rule checking layer, the one-hop constraint, clamping, refusal and logging, and the post-run rule violation and conservation checks. | #56, #57, #53, #58, #59, PR #163, PR #165, PR #168, PR #169, PR #170 |
| Lucas | Set up the React front end and app shell with mock playback data and seeking, and added front-end and lint checks to CI. | #151, #152, PR #164 |
| Derek | Implemented connection selection, the three REM–Metro connections, play, pause and rewind controls, and playback speed. | #75, #76, #80 to #87, PR #166 |
| Oussama | Implemented train-triggered pulsed transfer arrivals with corridor arrival events. | #18, PR #145 |
| Chris | Built the station map, sampled passenger markers and movement animation (committed November 4, merged November 8). | #69, #70, #71, PR #171, PR #172, PR #173 |
| Mustafa | Fixed NumPy counts in the dwell model from review and reviewed the controller interface. Started the crowding penalty (merged November 6). | PR #136, PR #147, #23 |
| Gur | Fixed platform occupancy during suspensions and the disruption preset targeting from review. Started the FastAPI backend skeleton (merged November 6). | PR #137, #153 |
| Samuel | Wrote the Sprint 2 wiki pages (summary, velocity, contractor estimate, retrospective, breakdown by individual) and added the Release 1 mockups to the wiki. | #156, #157, #158, #159, #160, #161 |

<img width="640" height="480" alt="Iteration-3-burndown" src="https://github.com/user-attachments/assets/e9fc73ce-914a-41b4-9260-27bd340b2d15" />

---

## Sprint 4

**Due:** November 17, 2026 (Release 1)

### Overall summary

Sprint 4 finished the decision engine and connected the simulator to the web app for Release 1. On the engine side, the team added the prediction error model, the connection protection, rolling-horizon and adaptive strategies (with irregularity detection and mode switching), downstream cost evaluation, boarding and alighting, the crowding penalty and capacity limits with left-behind passengers. On the API side, we set up the FastAPI backend, the station layout endpoint and the simulation run endpoint, and added Docker Compose for the backend and front end. The web app now runs real simulations: the station map, passenger markers and corridor animation, the operating rules and refusal view, connection data retrieval, and a run settings panel for the strategy, maximum hold, threshold, error magnitude, passenger flow and disruption. After the code freeze we cleared the high-severity SonarQube issues and about 50 medium ones, recorded the Release 1 presentation and demo, and met our stakeholder in person.

### Velocity and contractor estimate

**Did we accomplish what we planned?** Yes, for the code. The [Iteration 4 (Release 1) milestone](https://github.com/team-exception-handlers/TransitSync/milestone/4) has 27 task issues (57.5 estimated hours). 25 of them (52.5 h, 91%) are closed: 23 during this sprint and 2 (#45, #50) at the end of Sprint 3. All Release 1 code was finished on November 10 across 43 merged pull requests (#171 to #215 and #335 to #352). Six user stories had their last tasks finished this sprint: US-1.4 (#6), US-2.1 (#31), US-2.5 (#35), US-2.6 (#36), US-3.1 (#65) and US-3.2 (#66), 31 story points. We also closed stories whose tasks were done in earlier sprints: US-1.1 (#3), US-1.2 (#4), US-1.3 (#5), US-2.2 (#32), US-2.3 (#33), US-3.3 (#67) and US-3.4 (#68).

**What slipped?**
- Disruption configuration (#25) only has an on/off switch. The run endpoint only accepts one fixed REM delay, so the disruption types and presets from #29 still need API support. US-1.5 (#7) stays open until then.
- US-2.4 (#34) stays open: a new task for mandatory clearance waits (#206) was added on November 9.
- US-2.1 (#31), US-2.6 (#36) and US-3.1 (#65) were closed on November 17, once their demo steps passed after PRs #343 and #344. US-1.4 (#6) stays open: the dwell model (#22) is unit-tested but not yet used by the simulator, so every metro dwell is a fixed 30 s, and the app's runs never fill a train, so nobody is left behind. Tasks 1.4.5 (#393) and 1.4.6 (#394) cover this in Iteration 5.
- Stacked PRs #172 and #173 were merged into their parent branches instead of `main`, so the work only reached `main` through a catch-up merge (#208) on November 9.
- The last front-end PRs (#210 to #215) were merged on the morning of November 10 with quick reviews, and were flagged afterwards for a more thorough review.
- All 11 members have an [LLL] issue on the Release 1 milestone. The last three were added or fixed on November 17: #195 was moved onto the milestone, #268 was renamed to the required title format, and Derek opened #395.

**Was anything done early?** The SonarQube cleanup went further than planned: all 13 high-severity issues found after the freeze (#335, #336) and about 50 medium issues (#337) were fixed, against our goal of 20 mediums per iteration. The Release 2 mockups were also made (#216), and the Iteration 5 plan was posted on November 16.

**Contractor estimate:** about 110.5 hours at a junior contractor rate of $50/h CAD, for a total of **$5,525**. Engine and UI hours come from the estimates on each closed task issue. The other rows are estimated per task because time was not tracked this sprint.

| Area | Est. hours | Cost |
|---|---:|---:|
| Engine and API tasks (error model, connection protection, rolling horizon, adaptive switching, boarding, crowding and capacity, FastAPI, run endpoint, demo scenarios) | 41 | $2,050 |
| Web app tasks (station map, markers and animation, rules and refusal view, connection data, run settings panel) | 9.5 | $475 |
| Integration fixes outside the task estimates (catch-up merge, corridor walking fix, mode switches in the run response, Docker Compose) | 8 | $400 |
| SonarQube and Docker security cleanup (#335 to #337, #350 to #352) | 10 | $500 |
| Code review (43 PRs, including stacked PRs reviewed in order) | 12 | $600 |
| Release 1 presentation (slides, demo, code walkthrough, recording and editing) | 15 | $750 |
| Documentation (Sprint 3 wiki pages, wiki updates, README rewrite, meeting minutes, [LLL] issues) | 12 | $600 |
| Stakeholder meeting and preparation | 3 | $150 |
| **Total** | **110.5** | **$5,525** |

### Retrospective

Full board: [Iteration 4 retrospective](https://www.reetro.app/board/6ad0d8404566b2826f90636c/6afc78fbd7c791c4c261db1e)

**What went well?**
- The task doc and dependency graph made it clear who was blocked on whom, and the S4 - R1 tab was our single source of truth for Release 1.
- The PR size limit and the second reviewer for big PRs kept most reviews manageable.
- SonarQube issues were cleared right after the freeze (13 high and about 50 medium).
- Calling Dr. Amador Jimenez got us an in-person meeting after weeks of unanswered emails, and he gave much better feedback (and a government contact) than any email.
- Priyesh's recorded demo walkthrough helped the people presenting catch up.

**What went wrong?**
- The last batch of PRs was merged right before the code freeze with light reviews, and had to be flagged for a full review afterwards.
- Stacked PRs #172 and #173 were merged into their parent branches instead of `main`, and needed a catch-up PR.
- Front-end integration was left until the last day before the freeze, and some of it was written quickly to unblock other work.
- Only a few people understood how to use the UI the day before the stakeholder demo.
- Most of the retrospective boards were only filled in by one person.

**What improvements will we make?**
- Call the stakeholder first when we need him, and keep in-person visits going.
- Write meeting minutes during the meeting.
- Name the AI tool in every PR declaration, and fill in the template on every PR, even small ones.
- Put the next iteration's issues on milestones before the sprint starts.
- Avoid large stacked PRs, and always check the base branch before merging.
- Make sure more than one person can run and explain the UI, and keep recording walkthroughs.
- Everyone adds at least one or two cards to each retrospective board.

### Refactoring Summary
| Refactoring Type | Commit | Reason |
|---|---|---|
| Consolidate Conditional Return | [Commit](https://github.com/team-exception-handlers/TransitSync/commit/dcda56d4483a03f1677f23675da9ac86fb2ea8d3) | SonarQube flagged a function that returned an empty tuple on one path and a one-item tuple on another, which reads as a bug for any caller that unpacks it. The delays are now collected in a list and converted once, so every path returns the same kind of value. |
| Extract Function / Consolidate Conditional Return | [Commit](https://github.com/team-exception-handlers/TransitSync/commit/b05c66fb140dac082b43849b99ccbbc4b7b6a7ac) | SonarQube flagged connection protection for mixing empty and one-item tuples. A small shared `as_actions` helper now turns "a hold, or none" into the returned tuple, so every path returns the same kind of value and the other strategies can reuse it. |
| Consolidate Conditional Return | [Commit](https://github.com/team-exception-handlers/TransitSync/commit/4a9157d0d10e7a2d842ac9a66b271a986fbf0cd5) | SonarQube flagged headway regulation for returning an empty tuple on two paths and a one-item tuple on another. It now builds the hold only when the gap is shorter than the target and returns it through `as_actions`. |
| Consolidate Conditional Return | [Commit](https://github.com/team-exception-handlers/TransitSync/commit/9e7be03f3283297fad51d36694f68537cef7adc4) | SonarQube flagged the rolling-horizon strategy for returning an empty tuple when the plan had no hold and a one-item tuple otherwise. It now builds the hold only for a positive plan and returns it through `as_actions`. |
| Consolidate Conditional Return | [Commit](https://github.com/team-exception-handlers/TransitSync/commit/90b847afd3b1989be4d03221096e29c271a89258) | SonarQube flagged schedule-based holding for returning an empty tuple when a train is on time or late and a one-item tuple when it is early. It now builds the hold only for an early train and returns it through `as_actions`. |
| Replace Magic Literal with Constant | [Commit](https://github.com/team-exception-handlers/TransitSync/commit/24e45dbbf6a6711c5395c854a0e5c0922dcad2a6) | SonarQube flagged the same error message written three times in the dwell budget check. It is now one named constant shared by the type, overflow and range checks, so the message stays consistent and changes in one place. |
| Extract Method | [Commit](https://github.com/team-exception-handlers/TransitSync/commit/43492a8bf2e5c09457e6626f5b6e6ab66a172266) | SonarQube flagged a cognitive complexity of 16 (limit 15). The grid search combined a nested scoring function with two nested loops that seed the approximate search. The seeding moved into its own method, leaving the main function choosing between the exact and approximate modes. |
| Replace Conditional with Lookup Table / Extract Method | [Commit](https://github.com/team-exception-handlers/TransitSync/commit/45cd8e916c35d7a3f20d786eb983eee24fed6904) | SonarQube flagged a cognitive complexity of 27 (limit 15). One factory method checked and built every strategy type in a long chain of type checks. Each strategy now has a small builder chosen from a lookup table, and the shared checks are helpers, so every function handles one strategy. |
| Extract Method | [Commit](https://github.com/team-exception-handlers/TransitSync/commit/39d870d5571e4215d0a9a62a22cddf309235fde8) | SonarQube flagged a cognitive complexity of 21 (limit 15). The parser checked two number fields with copied logic and validated the rule action map three levels deep. The number check is now one shared helper and the rule map check is its own method, so the parser reads as a flat list of fields. |
| Extract Method | [Commit](https://github.com/team-exception-handlers/TransitSync/commit/73ae4d12c7005ce6de2e901db023f7429c20cb0e) | SonarQube flagged a cognitive complexity of 18 (limit 15). The forecast worked out each trip's starting stop, layover recovery and carried delay with nested conditions inside its loop. The trip-start calculation is now its own function and the per-stop choice became a simple reset. |
| Extract Function | [Commit](https://github.com/team-exception-handlers/TransitSync/commit/367c64931d8d3867db631d68fb38d87817c5de77) | SonarQube flagged a cognitive complexity of 16 (limit 15). One effect sized the canvas and drew the corridors, platforms, trains, passengers and the count label, each with its own loops and conditions. Each drawing step is now a small function, so the effect reads as a short list of steps. |
| Extract Function | [Commit](https://github.com/team-exception-handlers/TransitSync/commit/f862f5455c31ba0b6f21e038c8d1ef772f92df5b) | SonarQube flagged a cognitive complexity of 28 (limit 15). One function checked the mock header, ran five checks on every mapped platform inside two nested loops, then checked every layout was used. Each step is now its own function, and one helper checks and builds a single platform. |
| Extract Function / Consolidate Duplicate Loops | [Commit](https://github.com/team-exception-handlers/TransitSync/commit/10e2ec803ab5204c93a84b028f4a33e7d0383d3f) | SonarQube flagged a cognitive complexity of 41 (limit 15). One 200-line function validated six collections, four with copied loops. The repeated loop is now one shared helper with a small check per item type, and the header, track and event checks are their own functions. |

### Breakdown by individual

No GitHub release has been created for Release 1 yet. The table below covers the pull requests merged for the [Iteration 4 (Release 1) milestone](https://github.com/team-exception-handlers/TransitSync/milestone/4), plus the Release 1 presentation and documentation.

| Member | Contribution | Issues and PRs |
|---|---|---|
| Priyesh | Built the prediction error model, a test showing prediction errors drift between paired runs, and estimates in the decision audit. Fixed the high-severity SonarQube issues after the freeze and rewrote the README to follow the course template. Wrote the Iteration 4 and 5 task plans and dependency graphs, recorded the demo walkthrough, prepared the code walkthrough and did most of the code reviews. | #39, #192, #229, #191, PR #187, PR #193, PR #204, PR #335, PR #336, PR #346 |
| Darcy | Implemented connection data retrieval and connected the selected connection to simulation data. Set up SonarQube for VS Code and the front end and fixed about 50 medium SonarQube issues. | #78, #79, #334, PR #202, PR #209, PR #337, PR #351 |
| Amanda | Implemented the connection protection strategy, and made the users and impact and planning and process slides. | #51, #226, #227, #340, PR #201 |
| Ria | Prepared the passenger movement data for playback. Suggested calling the stakeholder, which got us the meeting. | #73, #195, PR #203 |
| Lucas | Implemented irregularity detection and adaptive mode switching. | #63, #64, #345, PR #194, PR #207 |
| Derek | Implemented rolling-horizon planning across stations and downstream cost evaluation, as four stacked PRs. | #61, #62, #395, PR #196, PR #197, PR #198, PR #199 |
| Oussama | Implemented passenger boarding and alighting. | #100, #349, PR #181 |
| Chris | Built the station map scaling, sampled passenger markers, corridor animation, the selected connection highlight, and the operating rules and refusal view. Added the connection list endpoint and connection selector loading, and the missing station canvas tests for US-3.1 (merged November 17). | #54, #55, #69 to #71, #77, #388, #389, PR #171, PR #172, PR #173, PR #174, PR #175, PR #341, PR #342 |
| Mustafa | Implemented the crowding penalty, the capacity limit with left-behind passengers (with a stateful test prototype) and the fixed-seed demo scenarios. Fixed corridor geometry caching from review. | #23, #24, #189, #185, PR #179, PR #186, PR #188, PR #190 |
| Gur | Set up the FastAPI backend and Docker Compose, and built the station layout and simulation run endpoints. Met the stakeholder with Samuel. | #153, #74, #180, #268, PR #176, PR #178, PR #184, PR #205 |
| Samuel | Built the run settings client and panel (strategy, maximum hold, threshold, error magnitude, passenger flow and disruption), mode-switch markers, passenger time-sync tests and the corridor walking fix, and merged the stranded station-map PRs. Fixed the Docker SonarQube security issues, recorded and edited the presentation, wrote the Sprint 3 retrospective and met the stakeholder. | #45, #50, #60, #72, #182, #183, #217, #223, #224, #267, PR #208, PR #210 to PR #215, PR #347, PR #348, PR #350, PR #352 |

The chart counts the 43 Iteration 4 issues on the project board. It starts at 41 because #45 and #50 were closed before the sprint began. Progress followed the planned line until November 10. It stayed flat until November 14, then dropped as the documentation work closed from November 15 to 17. Of the 8 issues still open, 7 are [LLL] issues and one is the disruption configuration task (#25).

<img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/d236fcdb-aebc-4fbb-9de8-c5644210d2a9" />

## Sprint 5

**Due:** December 1, 2026. The last pull requests were merged on December 2, and the `Iteration_5` tag is on the last merge to `main` that day ([#488](https://github.com/team-exception-handlers/TransitSync/pull/488)).

### Overall summary

Sprint 5 started Release 2 by building the comparison, parameter and results features on top of the Release 1 simulator. The app now has sidebar navigation between five views (Station view, Compare, Results, Scenario setup and Sources). The Compare view runs a holding and a no-holding simulation with the same seed side by side with synchronized controls, lets the user click a passenger and follow them in both runs, and shows connections made and time saved and lost under each panel. On the back end, each run now keeps one outcome record per passenger, passengers are matched across paired runs and split into better off, worse off and unaffected, and a cached run results endpoint returns the connection metrics. Scenarios can now be run as paired replications with common random numbers, with confidence levels and the number of replications needed. Scenario setup has controls for transfer volume, train frequency, onboard load, walking time and maximum hold, with validation and time-of-day presets, and the request and response types are generated from the API schema. The Results view has a passenger delay over time chart with hold markers, a holding versus no holding chart, and one Export control that saves the chart as a PNG or its data as a CSV. Disruptions can now be picked from presets. Every parameter shows where its value comes from and how reliable it is, and a Sources screen lists them all. We also added the post-run rule check to the Operating rules panel, mandatory clearance waits in connection protection, keyed random draws so paired runs share their random values, opt-in performance tests and speed-ups for large decisions and playback, and dependency vulnerability scanning with Dependabot.

### Velocity and contractor estimate

**Did we accomplish what we planned?** Partly. The [Iteration 5 milestone](https://github.com/team-exception-handlers/TransitSync/milestone/5) has 81 task issues (137 estimated hours), 13 user stories (71 story points) and 7 documentation issues. 61 of the tasks (94 h, 69% of the hours) are closed: 59 during this sprint and 2 (#89, #192) before it began. 36 pull requests were merged into `main` between November 18 and December 2, plus 5 stacked PRs merged into other branches. Eight stories were closed, 42 story points: US-4.1 (#230), US-4.2 (#231), US-4.3 (#232), US-5.1 (#249), US-5.2 (#250), US-6.4 (#286), US-7.1 (#309) and US-7.2 (#318). US-1.5 (#7) and US-2.4 (#34), left open from Release 1, were also closed once their demo steps passed.

**What slipped?**
- Twelve PRs were merged in the last six hours before the deadline on December 1 (the speed-ups, the export and replication stack and the dual-series chart), and four more (#484, #486, #487, #488) were merged the day after.
- Stacked PRs went wrong again, the same problem as #172 and #173 in Sprint 4. PR #419 was merged into #418's branch, so its "Closes" lines never ran and the US-4.3 tasks #242 to #247 and #285 had to be closed by hand on December 2. PRs #442, #445 and #446 were merged into their parent branches after those had already reached `main`, so the confidence levels, the required replication count and the PNG export only reached `main` when they were re-landed in #487 and #488 on December 2. The CSV download (#444) reached `main` through #443, but #306 is still open for the same reason.
- Five stories are still open. US-6.1 (#269) is missing the statistics panel and formatting (#270, #271). US-6.2 (#274) is missing the confidence range, the strategy selector and the paired comparison endpoint (#276, #277, #280), and the difference summary (#278) was never put on the milestone. US-6.3 (#281) is missing its front end (#282, #283). US-6.6 (#298) has no pull requests (#299 to #302). US-6.7 (#303) only waits on #306.
- The US-6.5 connection time distribution tasks (#293 to #297) were never put on the milestone. Lucas opened PR #481 for them on December 2, and it is not merged yet.
- Performance: the performance tests (#411) and five speed-up PRs (#420, #421, #427, #429, #430) were merged, but #412 to #414 are still open.
- US-1.4 (#6) is still open. Its two remaining tasks, using the dwell model in the simulator (#393) and making full trains visible (#394), were never assigned.
- The one-hop constraint bug (#399) is still open.

**Was anything done early?** The delay over time chart (US-6.4) was finished on November 21, the first Release 2 story to close. The disruption presets (#25), which slipped from Release 1, were finished with it. The whole Sources screen was done by November 23, including the back-end tasks #322 to #324. Ria also wrote the Epic 8 and Epic 9 issues (#448 to #455) for the next iteration.

**Contractor estimate:** about 142 hours at a junior contractor rate of $50/h CAD, for a total of **$7,100**. Task rows come from the estimates on each closed task issue. The other rows are estimated per task because time was not tracked this sprint.

| Area | Est. hours | Cost |
|---|---:|---:|
| Comparison and results tasks (side-by-side runs, following a passenger, comparison scores, passenger matching and split, outcome records, metrics, results endpoint, delay chart) | 43 | $2,150 |
| Replication and export tasks (dual-series chart, difference statistics, Export control, PNG export, export data in the results endpoint) | 9 | $450 |
| Scenario parameters and time-of-day presets | 14 | $700 |
| Sources and confidence labels (provenance endpoint and badges, Sources screen) | 11 | $550 |
| Decision engine tasks (rule check in the run response, clearance waits) | 5 | $250 |
| Sidebar views and performance tests | 4 | $200 |
| Work outside the milestone estimates (passenger selection, disruption presets, sources back end, keyed random draws, disruption timing fix, decision audit streaming) | 12 | $600 |
| Replication and export work outside the milestone estimates (paired replications, required replication count, CSV download, re-landing #487 and #488) | 8 | $400 |
| Performance speed-ups (#427, #429, #430) | 6 | $300 |
| Dependency scanning and Dependabot, AI_USAGE gaps | 3 | $150 |
| Code review (41 merged PRs) | 14 | $700 |
| Planning (Iteration 5 plan and dependency graph, Epic 8 and 9 issues) | 5 | $250 |
| Documentation and tooling (Sprint 5 wiki section, retrospective, meeting minutes, Deployment and other wiki pages, AGENTS.md and grilling skill, wiki edit log) | 8 | $400 |
| **Total** | **142** | **$7,100** |

### Retrospective

Full board: [Iteration 5 retrospective](https://www.reetro.app/board/6ad0d8404566b2826f90636c/6b0eee9b144daceb69fc4824)

**What went well?**
- Reviews were fast. 25 PRs were merged between November 18 and 28, and most were reviewed within a day.
- The iteration doc and dependency graph were posted the night the iteration started, and checking availability before exam season kept most people's tasks independent.
- Every PR had an AI_USAGE row, and big PRs got a second reviewer.
- SonarQube issues were fixed for real (hash-locked dependencies, non-root nginx, front-end coverage) instead of being marked safe.
- We spent time understanding the code we generate: the cleanup, the project handbook and AGENTS.md.

**What went wrong?**
- Release 1 came back at 80%, and almost all the lost marks were for documentation we didn't write, not for the code. We made the same mistake in SOEN 390.
- Eight stacked PRs went up on November 29 and weren't merged until the last hours before the deadline. Three of them were merged into branches instead of `main` and had to be re-landed the next day, and deep stacks left a teammate waiting for a chain to merge. "Avoid large stacked PRs" was already an improvement in Iteration 4.
- Some tasks depended on people who hadn't started yet.
- The plan's "Person 7" and "Person 9" numbering changed between iterations, which caused confusion, and some people picked up tasks that weren't theirs.
- Release cleanup ([LLL] issues, tags, release notes) was left for the deadline night.
- One PR got a long list of review comments that a self-review would have caught.
- Some decisions were made in DMs, CI runs take over 15 minutes, and the retrospective board was still filled in mostly by one person.

**What improvements will we make?**
- Go through the grading checklist on day 1 and give each documentation item an owner.
- Open PRs at least 3 to 4 days before the deadline, and keep them small, one story at a time, instead of one PR closing five issues.
- Assign issues to people by name on GitHub when the iteration starts.
- Run the grilling skill or a Claude review on our own branch before asking for reviews.
- Turn the stakeholder meeting notes into issues.
- Make decisions in the team channel or the issue so everyone sees them.
- Look at caching or splitting the CI jobs.
- Everyone adds cards to the retrospective board.

### Refactoring Summary
| Refactoring Type | Commit | Reason |
|---|---|---|
| Extract Function | [Commit](https://github.com/team-exception-handlers/TransitSync/commit/227872fd24f8037a92476727e8bef8d3a12a5693) | Releasing a departure and working out when a held train would have left without the hold both repeated the same dispatch and minimum-gap timing. Adding clearance waits (#206) would have meant changing it in two places. The timing is now one `departure_timing_s` function that both call, with hand-calculated test cases. |
| Extract Function / Introduce Value Object | [Commit](https://github.com/team-exception-handlers/TransitSync/commit/833d71d87ef5c5c0e5d1d67d8d22937b9bcae008) | The post-run rule check was one loop that checked holds and train gaps inline and could only raise an error with a list of strings, so the run response had nothing to show (#400). Each check is now a small function that returns a `RuleViolation` record (rule, time, train or platform, message), so the violations can be returned with the run and shown in the Operating rules panel. |
| Extract Function / Split Test | [Commit](https://github.com/team-exception-handlers/TransitSync/commit/a65451a8d1be102a3693ee43811e7e69c130b303) | One test looped over two strategies and checked the results payload, cache reuse and cache eviction together, so a failure didn't say which behaviour broke. It is now three tests (one parametrized by strategy), with shared helpers for creating a run and failing if the cache reruns the simulation. |

### Breakdown by individual

See the [Iteration 5 release](https://github.com/team-exception-handlers/TransitSync/releases/tag/Iteration_5) for the generated list of pull requests. The table below covers the pull requests opened or merged for the [Iteration 5 milestone](https://github.com/team-exception-handlers/TransitSync/milestone/5), plus documentation and planning.

| Member | Contribution | Issues and PRs |
|---|---|---|
| Priyesh | Returned the post-run rule check with each run and showed it in the Operating rules panel. Built passenger selection, keyed random draws so paired runs share their random values (his [LLL] deep dive for #191), the Sources screen, passenger matching across paired runs with the better off, worse off and unaffected split, the comparison scores under both Compare panels, and following a passenger in both panels. Added dependency vulnerability scanning with Dependabot, filled the AI_USAGE gaps, fixed the CSV export output, and wrote the Deployment page and the dependency scanning comparison on the wiki. | #192, #237 to #240, #242 to #247, #284, #285, #319 to #321, #400, #482, #483, #485, PR #397, PR #401, PR #406, PR #415, PR #418, PR #419, PR #432, PR #484, PR #486 |
| Darcy | Added sidebar navigation between the five Release 2 views and the side-by-side Compare view, with paired holding and no-holding runs and synchronized controls (US-4.1). | #408, #233 to #236, PR #409 |
| Amanda | Added mandatory clearance waits to connection protection (her [LLL] deep dive for #340) and built the holding versus no holding dual-series chart (US-6.2). Merged Chris's replication and export stack, and re-landed the confidence levels, required replication count and PNG export that had been merged into branches instead of `main`. | #206, #275, #279, #305, PR #433, PR #447, PR #487, PR #488 |
| Ria | Finished her [LLL] runtime verification of the operating rules on run event logs, the parameter provenance and confidence levels endpoint, and the provenance badges across the app (US-7.1). Wrote the Epic 8 and Epic 9 issues for the next iteration, and updated the Infrastructure and Tools, Library Comparisons and Missing Knowledge wiki pages. | #195, #310 to #317, #448 to #455, PR #396, PR #398, PR #402 |
| Lucas | Opened PR #481 on December 2 for the connection time distribution and histogram (US-6.5). It is not merged yet, and the US-6.3 front end tasks are still open. | #282, #283, #293 to #297, PR #481 |
| Derek | Added opt-in performance tests for the targets on the Performance page, and streamed decision audits and bound keyed prediction draws to cut run cost. Then sped up the Coordinated strategy and station-view playback, merged on December 1. | #411 to #414, PR #416, PR #420, PR #421, PR #427, PR #429, PR #430 |
| Oussama | No pull requests this sprint. His block 10 tasks (US-6.6) are still open. | #299 to #302 |
| Chris | Built paired replications with common random numbers and confidence levels, the required replication count, the Results Export control, PNG and CSV export, export data in the run results endpoint, and a test for the parameter sources (US-7.2), as eight PRs merged on December 1. | #304 to #307, #318, #436 to #439, PR #434, PR #440 to PR #446 |
| Mustafa | Built one connection outcome record per passenger, the connection metrics computed from them, and the cached run results endpoint, then split the results tests by behaviour. | #241, #272, #273, PR #405, PR #407, PR #410 |
| Gur | Built the passenger delay over time chart with hold markers and hover readout, and the disruption presets with their time and magnitude (US-6.4). Then fixed the disruption timing and showed holds on the delay chart. | #25, #286 to #291, PR #403, PR #426 |
| Samuel | Built scenario parameters and time-of-day presets end to end (US-5.1, US-5.2): the scenario config, applying them to API runs, TypeScript types generated from the API schema (his [LLL] deep dive for #267), the parameter controls with validation and the preset picker. Added the grilling skill and AGENTS.md, the wiki edit log workflow and the release note links in the README. Logged the stakeholder and user feedback as issues, and wrote the Sprint 5 wiki section, retrospective and meeting minutes. | #251 to #265, #366 to #386, #456 to #462, PR #387, PR #390, PR #392, PR #417, PR #422 to PR #425 |

The chart counts the 101 issues on the Iteration 5 milestone (pull requests left out), from the start of the sprint to the last merge on December 2. It starts at 99 because #89 and #192 were closed before the sprint began. Only four issues closed in the first three days, while the Iteration 4 PRs (#341 to #344) were merged. Most of the drop came from November 21 to 23 (outcome records, metrics, the delay chart, sources and the rule check) and on November 26 (parameters, presets and passenger matching). It stayed flat from November 28 to 30, then dropped on December 1 (the documentation, export and dual-series chart) and December 2 (the stories whose demo steps passed, the US-4.3 tasks and the re-landed PRs). Of the 25 issues still open, 5 are stories (US-6.1, US-6.2, US-6.3, US-6.6 and US-6.7), 14 are Release 2 tasks still to do, 3 are the performance tasks (#412 to #414), 2 are the US-1.4 tasks (#393, #394) and one is the one-hop bug (#399).

<img width="640" height="480" alt="Iteration 5 burndown chart" src="https://github.com/user-attachments/assets/af98d08d-1831-472b-bf66-d8d14532d15f" />

## Sprint 6

**Due:** December 15, 2026. The last pull request was merged that evening at 11:37 PM, and the `Iteration_6` tag is on that merge to `main` ([#550](https://github.com/team-exception-handlers/TransitSync/pull/550)).

### Overall summary

Sprint 6 finished most of the Release 2 results work left over from Sprint 5 and added five new features. The Results view now has a connection outcome statistics panel, a connection time histogram with percentile markers and a second strategy overlay, a helped versus harmed breakdown, and results by time of day with a band filter. The Compare view can now pick which holding strategy to compare against no holding, shows confidence ranges for both, and shows the difference between them, backed by a new paired comparison endpoint. New this sprint: a full service day can be simulated and played back (US-8.1), a parameter sensitivity sweep with a tornado chart (US-9.1), an example picker and a "how it works" guide with help text on every control (US-11.1), and a summary board at the top of Compare with the headline result (US-12.1). The station view got a legend for passengers and trains. On the back end, the API now has a rate limit, run slots and a time limit, the one-hop operating rule refuses holds in real runs, the two sides of a comparison run in parallel worker processes, keyed random draws are compiled for full-day runs and give the same values on every platform, app logs show up in Docker, and CI fails when the benchmark slows down. Following the Release 1 feedback, we removed the simulator code that only tests used, renamed the front-end files to kebab-case with an ESLint rule to keep them that way, filled the AI_USAGE gaps and wrote the Deployment page.

### Velocity and contractor estimate

**Did we accomplish what we planned?** Mostly. The [Iteration 6 milestone](https://github.com/team-exception-handlers/TransitSync/milestone/6) has 47 issues, and 41 are closed. They include the Sprint 5 carry-overs, plus the Epic 12 tasks, #278, #293 and #455, which were added to the milestone after the sprint. 34 task issues were closed this sprint, for 60.5 estimated hours. Five stories were closed, 17 story points: US-6.5 (#292), US-8.1 (#449), US-9.1 (#454), US-11.1 (#471) and US-12.1 (#476). 34 pull requests from the team and 12 Dependabot updates were merged into `main` between December 3 and 15.

**What slipped?**
- US-6.1 (#269), US-6.2 (#274), US-6.3 (#281) and US-6.6 (#298) have all their original tasks closed, but the stories are still open until their demo steps are checked. US-6.2 also gained two new tasks: passengers capped at the run end in each time bucket (#545) and fitting replication requests within the API time limit (#546, unassigned).
- Saving and loading named scenarios (US-10.1, #468 and #469): PRs #511 and #512 have been open since December 6 and are not merged.
- US-6.7 (#303) has all its tasks closed but is still open until its demo steps are checked. Its CSV download task (#306) was closed on December 17, since the code reached `main` through #443 in Sprint 5.
- Performance: #412 to #414 are still open. PR #515 compiled the keyed draws as a step toward the 30 s full-day target (#414).
- US-1.4 (#6) is still open for a second sprint. Its tasks #393 and #394 were never assigned.
- US-7.3 (result ranges, #326 to #333) was not started.
- Most of the results work landed at the end: 5 PRs were merged on the evening of December 14 and 8 more on December 15, the last at 11:37 PM.
- #503 (kebab-case rename) is still open even though the rename was done in #534 under #533, so it can be closed as a duplicate.

**Was anything done early?** The examples and onboarding guide (US-11.1, #502) were merged on December 5 and the full service day (US-8.1, #507) on December 6. The connection time distribution (US-6.5) closed on December 10, and the sensitivity back end (#514) was merged on December 9, so the chart could follow on the 14th.

**Contractor estimate:** about 110.5 hours at a junior contractor rate of $50/h CAD, for a total of **$5,525**. Task rows come from the estimates on each closed task issue. The other rows are estimated per task because time was not tracked this sprint.

| Area | Est. hours | Cost |
|---|---:|---:|
| Results and comparison tasks (outcome statistics, holding versus no holding comparison, helped versus harmed, connection time distribution, results by time of day, export) | 39 | $1,950 |
| New feature tasks (full service day, parameter sensitivity, examples and guide, simulation summary) | 21.5 | $1,075 |
| API rate limit, run slots and time limit, and the Security page | 4 | $200 |
| Refactoring from the Release 1 feedback (unused simulator modules, station topology at startup, kebab-case file names) | 5 | $250 |
| [LLL] work (parallel comparison workers, compiled keyed draws) | 8 | $400 |
| Logging in Docker, benchmark fix, CI slowdown check and platform-identical keyed draws | 6 | $300 |
| Dependabot setup fixes and dependency updates | 4 | $200 |
| Documentation (AI_USAGE, Deployment, Release 1 feedback rules, Design Patterns, Performance, Mathematical Foundations, Security, Architecture, Logging and Naming Conventions pages) | 8 | $400 |
| Code review (34 merged team PRs) | 12 | $600 |
| Planning and the Sprint 6 wiki section | 3 | $150 |
| **Total** | **110.5** | **$5,525** |

### Retrospective

Full board: [Iteration 6 retrospective](https://www.reetro.app/board/6ad0d8404566b2826f90636c/6b245ca75af7c5e9c86aa7e3)

**What went well?**
- The Release 1 feedback was fixed properly: the API rate limit, removing dead code, the kebab-case ESLint rule and the Deployment page.
- The iteration doc and dependency graph were posted on day 1 with independent tasks, and the Iteration 7 doc was already out on December 15.
- PRs said how many reviewers they needed based on their size, and reviews were quick.
- Early merges like US-11.1 (December 5) and the full service day (December 6) kept the first week moving.
- New CI checks catch regressions on their own: the file-name lint rule and the benchmark slowdown check.
- People asked in the channel who needed help before the deadline.

**What went wrong?**
- Most merges were left for deadline day: 8 PRs merged on December 15, the last at 11:37 PM.
- Some PRs sat for days after review. #511 and #512 have been open since December 6.
- Tasks were carried over with nobody assigned. #393 and #394 are on their second sprint, and #546 has no owner.
- Large PRs needed two reviewers on the last day (#539, #548).
- Some review requests asked for an approval only, with no comments.

**What improvements will we make?**
- Put every task we work on into the iteration milestone. The Epic 12 tasks, #278, #293 and #455 weren't in it, so the burndown missed them.
- Close a story as soon as its last task merges and its demo steps pass. US-6.1, 6.2, 6.3 and 6.6 have all their tasks done but are still open.
- Test anything that uses random numbers on both a Mac and Linux or Windows. We only found the Apple Silicon draw difference (#543) by accident.
- Reviews should show we read the change, not just approve it.

### Refactoring Summary
| Refactoring Type | Commit | Reason |
|---|---|---|
| Remove Dead Code | [Commit](https://github.com/team-exception-handlers/TransitSync/commit/5aaefe88998e96ea780e515365609c2fec67524f) | The Release 1 feedback pointed out simulator modules that only tests used (#491). The run time sampler and the train generator were deleted with their tests, since the API builds trains from the timetable. The three tests that borrowed the generator now use a small test helper. |
| Remove Dead Code / Move Function | [Commit](https://github.com/team-exception-handlers/TransitSync/commit/1318e87be7b86b78f6d315f3a74c8b8244643d04) | `simulator/network.py` was still imported only by tests (#523). The API now uses it at startup to check that each selectable connection's two platforms share a transfer corridor, so a bad connection fails at startup instead of mid-run, and the other unused files were removed. |
| Rename File | [Commit](https://github.com/team-exception-handlers/TransitSync/commit/6d3fc48a6c3d8913ac6bcb1b4466a197b5bdba2f) | Front-end file names mixed PascalCase and kebab-case, against the Naming Conventions page (#533). 55 files were renamed with `git mv` and their imports updated, and an ESLint rule now fails CI on a file or folder name that isn't kebab-case. |

### Breakdown by individual

See the [Iteration 6 release](https://github.com/team-exception-handlers/TransitSync/releases/tag/Iteration_6) for the generated list of pull requests. The table below covers the pull requests opened or merged between December 3 and 15, plus documentation.

| Member | Contribution | Issues and PRs |
|---|---|---|
| Priyesh | Added full service day runs and playback (US-8.1), the simulation summary and summary board in Compare (US-12.1), the sensitivity chart, and the station map legend. Added the API rate limit, run slots and time limit and rewrote the Security page. Fixed the one-hop rule, removed the test-only simulator modules and checked the station topology at startup. Kept Dependabot working, filled the AI_USAGE gaps, added the Release 1 feedback rules and wiki checker, and wrote the Deployment page. | #378, #383, #399, #450 to #452, #455, #477 to #480, #482, #489, #491, #523, #529, PR #490, PR #492, PR #504 to PR #508, PR #510, PR #519, PR #522, PR #524, PR #528, PR #530 to PR #532, PR #536, PR #537 |
| Darcy | [LLL] Ran both sides of a comparison in parallel worker processes. | #334, PR #526 |
| Amanda | Built the paired comparison endpoint with each strategy's time to depart and confidence intervals, then the confidence ranges, strategy selector and difference summary in Compare (US-6.2). Updated the Design Patterns, Performance, Mathematical Foundations, Security and Architecture wiki pages. | #276 to #278, #280, #545, PR #539, PR #541, PR #548 to PR #550 |
| Ria | Built the parameter sensitivity back end (US-9.1): the parameter ranges, the one-at-a-time sweep runner and the results endpoint. | #463 to #465, PR #514 |
| Lucas | Built the connection time histogram with percentile markers and the strategy overlay (US-6.5), then the helped versus harmed display and magnitude breakdown (US-6.3). | #282, #283, #292 to #297, PR #481, PR #513, PR #540 |
| Derek | [LLL] Compiled the keyed prediction-error draws to speed up full-day runs. The other performance tasks are still open. | #412 to #414, PR #515 |
| Oussama | Built results by time of day (US-6.6): the breakdown chart, band filter, bucketing and the time-of-day statistics in the run results endpoint. | #299 to #302, PR #547 |
| Chris | Opened PRs for saving run settings under a name and listing, loading and deleting saved scenarios (US-10.1) on December 6. They are not merged yet. | #306, #468, #469, PR #511, PR #512 |
| Mustafa | Added the connection outcome statistics panel with value formatting and units to Results (US-6.1). | #270, #271, PR #527 |
| Gur | Built the examples and onboarding guide (US-11.1): the example picker with a "bad day" scenario, the "how it works" panel and help text on the controls. | #386, #472 to #474, PR #502 |
| Samuel | Renamed the front-end files to kebab-case and enforced it with ESLint. Added app logs in Docker, logging from the comparison workers, fixed the benchmark's startup runs and made CI fail on a slowdown. Made keyed normal draws identical on every platform. Updated the Logging, Performance and Naming Conventions pages and wrote the Sprint 6 wiki section. | #525, #533, #535, #543, PR #534, PR #538, PR #544 |

The chart counts the 47 issues on the Iteration 6 milestone, including the Sprint 5 carry-overs and the Epic 12 tasks, #278, #293 and #455, which were added to the milestone after the sprint. It starts at 40 because #503 and #523 were opened during the sprint, and #279, #305, #439, #483 and #485 were closed on the evening of December 2, when the last Sprint 5 PRs were re-landed. Progress was steady in the first week (onboarding, the full day, the distribution and the one-hop fix) and stayed flat on December 12 and 13 while the results and summary PRs were in review. It then dropped on December 14 (the sensitivity chart and the summary board) and on December 15 (most of the results work). Of the 6 issues still open, 3 are the performance tasks (#412 to #414), 2 are the saved scenario tasks (#468, #469) and one is the duplicate rename issue (#503).

<img width="640" height="480" alt="Iteration 6 burndown chart" src="https://github.com/user-attachments/assets/bfaeaa75-cb36-4548-ba94-d8d41091946f" />
