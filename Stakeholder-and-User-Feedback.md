# Stakeholder and User Feedback

Who has used TransitSync so far, what they told us, and how it changes our plan. Every piece of feedback has its own GitHub issue, labelled `[FEEDBACK]` in the title.

## Rollout so far

| Release | How it runs | Who has seen it |
|---|---|---|
| Release 1 (November 17, 2026) | Locally with Docker Compose (`docker compose up --build`), see the README | Our stakeholder, Dr. Luis Amador Jimenez (Concordia, transportation systems), in an in-person demo on November 13, 2026 |
| Release 1 | Same local setup, on Amanda's machine | Five students outside the team (Sophie, Kevin, Amira, Tessa and Jess), in an informal test run by Amanda on the weekend of November 14–15, 2026 |

The app only runs on a developer's machine for now, so every session so far has been in person with a team member present.

## Rollout plan

| When | Who | How |
|---|---|---|
| Release 2 (February 2027) | Dr. Amador Jimenez again, plus transit-planning contacts he or our secondary contacts can introduce | Guided session: each person tries the same tasks (pick a connection, run a scenario, change the strategy and maximum hold, read the decision view), and we note where they get stuck |
| Release 2 | The same five students plus new ones | Repeat the task-based test after the UI fixes below, to check they helped |
| Final release (April 2027) | Transit planners (the primary persona) | Hosted demo build so people can try it without installing anything |

For every session we record the date, who took part, what they tried and what they said, and open one GitHub issue per piece of feedback. Participants are covered by the [[User Consent and License Agreement]].

## Stakeholder meeting, November 13, 2026

Samuel and Gur demoed Release 1 to Dr. Amador Jimenez in EV 6.159. He thinks the system could really help city planners and that the project could go far, and he gave us a government trade contact to approach around the final release, once we have results. Notes from the meeting are also on [[Meeting Minutes]].

| # | Feedback | Issue | What it means for TransitSync |
|---|---|---|---|
| 1 | Trains need a full-stop safety clearance, and a 300 s hold on the metro makes no sense | [#366](https://github.com/team-exception-handlers/TransitSync/issues/366) | Our maximum hold defaults to 300 s and the slider goes up to 300 s. Lower it to a realistic, sourced value and model the clearance buffer |
| 2 | Warn that hold limits and violations are illustrative and not calibrated to real safety regulations (legal liability) | [#367](https://github.com/team-exception-handlers/TransitSync/issues/367) | Add a notice in the app, the README and the license page |
| 3 | Make the diagrams geometrically representative, or say they are not | [#368](https://github.com/team-exception-handlers/TransitSync/issues/368) | Label the station map as a schematic now. Two of the three interchanges still reuse McGill's geometry |
| 4 | Model real station geometry, including level changes; this may need physical mapping | [#369](https://github.com/team-exception-handlers/TransitSync/issues/369) | Map stairs, escalators and elevators, with a walking speed per segment |
| 5 | Hallway width, corners and intersections slow passengers down; flow separation might help, and a perfectly aligned transfer can create heavy flow | [#370](https://github.com/team-exception-handlers/TransitSync/issues/370) | Our corridors have one throughput cap. Add width and slowdowns per segment, and test flow separation |
| 6 | Use different walking speeds (strollers, older riders) and show what share of each group made the connection | [#371](https://github.com/team-exception-handlers/TransitSync/issues/371) | Add rider groups with their own speeds, and report results per group |
| 7 | Categorize delay types; the underground metro isn't affected by weather but the REM is | [#372](https://github.com/team-exception-handlers/TransitSync/issues/372) | Add delay categories and a weather setting that only affects the REM |
| 8 | Consider trains sharing a track (one passes, then the next) | [#373](https://github.com/team-exception-handlers/TransitSync/issues/373) | Add single-track operation as a disruption type |
| 9 | Planners reschedule from the previous month's data | [#374](https://github.com/team-exception-handlers/TransitSync/issues/374) | Support loading a month of observed delays and comparing schedules over it |
| 10 | Show how much the connection gap shrinks and what that saves compared with buying vehicles (about 15 million dollars for a second-hand train) | [#375](https://github.com/team-exception-handlers/TransitSync/issues/375) | Add gap and cost-saving metrics to the results epic |
| 11 | Make the tool flexible enough for other networks (he showed Ottawa as an example) | [#376](https://github.com/team-exception-handlers/TransitSync/issues/376) | Choose between an in-app map drawer and a map importer, then test one interchange outside Montreal |
| 12 | Think about the whole trip chain, like park and ride | [#377](https://github.com/team-exception-handlers/TransitSync/issues/377) | Out of scope this year; noted as a future extension |

## User testing with five students, November 14–15, 2026

Amanda had five students outside the team try Release 1 over the weekend and noted what each of them said. None of them work in transit; one (Sophie) rides the REM every day.

**What worked:** the problem made sense right away to someone who commutes on the REM, the run was smooth, setup was easier than expected, and seeing why a train was held felt "satisfying, like watching a replay".

| Tester | Feedback | Issue |
|---|---|---|
| Sophie | Couldn't tell what the dots were (people or trains); asked for colours or a legend | [#378](https://github.com/team-exception-handlers/TransitSync/issues/378) |
| Sophie | "Headway" only made sense once explained; just say "time until the next train" | [#379](https://github.com/team-exception-handlers/TransitSync/issues/379) |
| Kevin | Bug: switching from Bonaventure to McGill mid-run didn't restart, it dropped him into the middle | [#380](https://github.com/team-exception-handlers/TransitSync/issues/380) |
| Kevin | Bug: dragging the timeline back fast made passengers teleport | [#381](https://github.com/team-exception-handlers/TransitSync/issues/381) |
| Amira | Had to scroll the timeline to find each decision; wants to click one and jump to it | [#382](https://github.com/team-exception-handlers/TransitSync/issues/382) |
| Amira, Tessa | Unclear who "wins" at the end; wants a headline number and a summary page comparing the strategies | [#383](https://github.com/team-exception-handlers/TransitSync/issues/383) |
| Tessa | Buttons too small on her laptop; the UI looks plain for the work behind it | [#384](https://github.com/team-exception-handlers/TransitSync/issues/384) |
| Jess | Strategy names alone weren't clear ("connection protection sounds like a phone plan"); wants a one-line description under each | [#385](https://github.com/team-exception-handlers/TransitSync/issues/385) |
| Jess | Wants a "bad day" mode where something goes wrong | [#386](https://github.com/team-exception-handlers/TransitSync/issues/386) |

**Pattern:** most of the feedback is about explaining the screen to people who aren't transit experts: what the symbols mean, what the terms and strategies mean, and what the result is. That matters for the demo, where people will walk up with no context.

## How the feedback changes our plan

These are the team's proposals. The final priorities will be set at the Iteration 5 planning meeting and shown on the issues' milestones.

- **Quick fixes for Iteration 5:** the liability notice ([#367](https://github.com/team-exception-handlers/TransitSync/issues/367)), labelling the map as a schematic ([#368](https://github.com/team-exception-handlers/TransitSync/issues/368)), and a realistic maximum hold ([#366](https://github.com/team-exception-handlers/TransitSync/issues/366)). They are small changes, and they fix the points the stakeholder was most concerned about.
- **Bugs for Iteration 5:** the station switch ([#380](https://github.com/team-exception-handlers/TransitSync/issues/380)) and timeline scrubbing ([#381](https://github.com/team-exception-handlers/TransitSync/issues/381)) bugs from the student test.
- **UI clarity for Release 2:** legend ([#378](https://github.com/team-exception-handlers/TransitSync/issues/378)), plain-language terms ([#379](https://github.com/team-exception-handlers/TransitSync/issues/379)), strategy descriptions ([#385](https://github.com/team-exception-handlers/TransitSync/issues/385)), larger buttons ([#384](https://github.com/team-exception-handlers/TransitSync/issues/384)), jumping to a decision ([#382](https://github.com/team-exception-handlers/TransitSync/issues/382)) and an easy "bad day" scenario ([#386](https://github.com/team-exception-handlers/TransitSync/issues/386), which reuses the existing disruption presets).
- **Results for Release 2:** a summary screen with a headline number ([#383](https://github.com/team-exception-handlers/TransitSync/issues/383)), which builds toward the cost metrics in [#375](https://github.com/team-exception-handlers/TransitSync/issues/375).
- **Release 2:** walking speeds by rider type ([#371](https://github.com/team-exception-handlers/TransitSync/issues/371)) and delay categories with weather ([#372](https://github.com/team-exception-handlers/TransitSync/issues/372)). Both fit the Changing Simulation Parameters epic that Release 2 already covers.
- **Final release:** real station geometry ([#369](https://github.com/team-exception-handlers/TransitSync/issues/369)), corridor flow ([#370](https://github.com/team-exception-handlers/TransitSync/issues/370)), shared track ([#373](https://github.com/team-exception-handlers/TransitSync/issues/373)), monthly planning ([#374](https://github.com/team-exception-handlers/TransitSync/issues/374)), cost metrics ([#375](https://github.com/team-exception-handlers/TransitSync/issues/375)) and support for other networks ([#376](https://github.com/team-exception-handlers/TransitSync/issues/376)). Some of these need field data or a decision on the map format first.
- **Not planned:** park and ride ([#377](https://github.com/team-exception-handlers/TransitSync/issues/377)).

The Iteration 5 plan from November 16 keeps the issues already planned for that iteration, so the feedback issues above start being scheduled from Iteration 5 planning onward.
