# Meeting Minutes

Minutes for each team meeting, oldest first. Attendance was not taken at most meetings, so it is reconstructed from the team chat: **Attendance** lists who the chat shows was there, and **Absent** lists who said they couldn't make it. Team: Amanda, Christopher (joined Oct 7), Darcy, Derek, Gur, Lucas, Mustafa, Oussama, Priyesh, Ria, Samuel.

## 2026-09-07: Choosing the project idea

**Format:** Zoom, 6:00 p.m. (recorded, link in the Discord #recordings channel)
**Attendance:** Priyesh (host), Samuel, Mustafa, Gur, Darcy (left early); others not recorded
**Absent:** Oussama
**Note taker:** Recording (shared by Samuel)

### Notes
- Went through the ideas in the shared ideas doc and the list of potential 490 projects.
- Meeting was recorded so people who couldn't attend could catch up and vote.
- Shortlisted the Medico-Legal AI project (has a stakeholder) and Gur's STM/REM train coordination idea.
- Darcy, before leaving: open to a project with or without a stakeholder; prefers the ideas that rely less on AI.

### Action items
- [x] Gur to write a half-page pitch for the train coordination idea (done Sept 9)
- [x] Vote on the project in Discord polls (STM/REM idea chosen Sept 11, with Medico-Legal AI as the fallback if the proposal was rejected)
- [x] Write and submit the proposal (submitted Sept 14; name "TransitSync" chosen by vote, suggested by Ria)

## 2026-09-10

**Attendance:** All team members we present
**Absent:**  n/a
**Note taker:**  Samuel

In this first meeting we discussed the email that we must sent to the stm as well to the PHD students in Concrodia that can potentially our stakeholder. We also planned what must be done for the 29th of September and shared the tasks in our todo list.

### Notes
- Let the team know when a task is done.
- Send the emails to the stakeholders and update our Professor.

### Action items
- [ ] Create the wiki and fill up the pages that can be filled for now.
- [ ] Create the readme file of the repo.
- [ ] Plan next meeting

## 2026-09-19: Stakeholder choice and Sprint 1 plan

**Format:** Discord, 3:00 p.m.
**Attendance:** Samuel, Priyesh, Gur, Amanda, Mustafa, Ria, Darcy, Lucas (Mustafa, Ria, Darcy and Lucas left before the end)
**Absent:** Derek; Oussama (at work)
**Note taker:** Samuel

### Notes
- Agreed on what the software does: a simulator and decision-support tool for STM Metro and REM transfers at Gare Centrale/Bonaventure, McGill and Édouard-Montpetit.
- Two professors had replied to the stakeholder emails. Discussed Dr. Luis Amador Jimenez (detailed feedback on the proposal) and Dr. Zachary Patterson. Mustafa would only choose Luis if expectations for working with him were set from the start.
- Also discussed emailing the STM contact (François Vassivière) to see what data or help he could offer.
- Sprint 1 is due Sept 29. Samuel suggested tasks based on the rubric; the team would look at them over the next few days.

### Action items
- [x] Vote on the stakeholder in Discord (closed Sept 20: Dr. Amador Jimenez as primary stakeholder; Zachary Patterson and Tommaso Schettini as secondary contacts)
- [x] Samuel to email the stakeholders and the STM contact (sent Sept 21)
- [x] Put the Sprint 1 tasks in the "SOEN490 Stuff to Do" sheet (done Sept 24)

## 2026-10-15: Iteration 2 planning and Sprint 1 retrospective

**Format:** Discord, 9:00 p.m.
**Attendance:** Priyesh, Samuel, Mustafa, Christopher (joined late); others not recorded
**Absent:** Not recorded
**Note taker:** Samuel

### Notes
- Sprint 2 is due Oct 20. The goal is to have Epic 1 (simulation engine, #2) done by then.
- Coding tasks are split per person in the "Iteration 2 Stuff to do" doc; everyone adds themselves.
- Data collection (Data Collection Plan doc) should be complete by mid-November. Members sign up for time slots on When2meet.
- Went over the data sources: the STM GTFS feed (developer portal) and the REM feed on Transitland. Both are loaded into the team's Supabase project.
- Sprint 1 retrospective: everyone adds their thoughts to the Reetro board by Tuesday.

### Action items
- [x] Everyone signs up for Iteration 2 coding tasks
- [x] Everyone adds Sprint 1 thoughts to the Reetro board
- [ ] Sign up for data collection sessions (field data tasks were later moved out of Release 1)
- [x] Priyesh to get PR #101 (Claude setup) reviewed and merged (merged Oct 17)

## 2026-10-25: No meeting (midterms)

No meeting because of midterms. Instead:
- Priyesh created a shared doc for any concerns to address before Iteration 3.
- Samuel posted the Sprint 2 retrospective board.
- The Iteration 3 task doc and dependency graph were posted Oct 28 in place of a planning meeting, and members assigned themselves.
- Team rules agreed in chat after Iteration 2: keep PRs small; PRs over 250 source lines need 2 reviewers; review AI-generated code before submitting it.

## 2026-11-04: Release 1 planning

**Format:** Discord, 8:00 p.m.
**Attendance:** Priyesh, Samuel, Mustafa, Christopher (joined late); others not recorded
**Absent:** Not recorded
**Note taker:** Samuel

### Notes
- The "S4 - R1" tab of the "SOEN490 Stuff to Do" sheet now has all Release 1 work (single source of truth).
- Release 1 presentation plan and slides shared. The presentation is pre-recorded, 20 minutes, with about 5 presenters.
- Everyone does the 5 "Everyone" rows: [LLL] issue, peer evaluations, contribution write-up, AI disclosure and keeping SonarQube clean.
- Coders (8) take one coding block plus one non-coding task; non-coders take three non-coding tasks. Blocks 4 and 5 are the heaviest.
- Key dates: run format meeting Thu Nov 5, open PRs #171 to #175 merged Fri Nov 6, code freeze Mon Nov 9 at night, Release 1 due Nov 17.
- Christopher's five Iteration 3 front-end PRs (#171 to #175) need reviews; #171 to #173 are stacked and must be reviewed in order.
- Stakeholder feedback is required for Release 1, but Dr. Amador Jimenez hasn't answered emails.
- Discussed the [LLL] tagging rule. Confirmed later (Nov 7): Release 1 only needs one [LLL] issue per person.

### Action items
- [x] Everyone signs up for a coding block or tasks in the S4 - R1 tab
- [x] Priyesh to restructure the US-3 tasks so stories can be done one at a time
- [x] Samuel to email Dr. Amador Jimenez for his office hours (sent; he was later reached by phone)
- [x] Christopher to switch his PR descriptions to the team template
- [x] Finish all Release 1 code by the code freeze (done Nov 10)
- [ ] Everyone creates their [LLL] issue on the Release 1 milestone

## 2026-11-12: Demo walkthrough

**Format:** Zoom, 9:30 p.m. (recorded)
**Attendance:** Priyesh, Samuel
**Note taker:** Recording

### Notes
- Priyesh walked through how to run and use the Release 1 front end, to prepare for the stakeholder meeting and the demo part of the presentation.
- Found that dwell time was set to 0, so metro trains disappeared as soon as they arrived; a placeholder value was used for the demo (branch `fix/metro-stop-dwell`).
- The demo recording was shared in the #recordings channel.

### Action items
- [x] Samuel and Gur to use the `fix/metro-stop-dwell` branch for the stakeholder meeting

## 2026-11-13: Stakeholder meeting with Dr. Amador Jimenez

**Format:** In person, EV 6159, 2:00 p.m.
**Attendance:** Samuel, Gur, Dr. Luis Amador Jimenez
**Absent:** The rest of the team (work or class)
**Note taker:** Samuel

### Notes
- Demoed Release 1. Dr. Amador Jimenez really believes in the system and thinks it would be useful for city planners. He gave us the business card of a government contact.
- Main request: make the tool more flexible so it can model other stations and connections.
- Feedback for the model: narrow corridors and turns slow transfers; test a range of walking speeds; calibrate the hold limits and train spacing; make the station diagram closer to the real layout.
- Best way to reach him: phone or email.
- All 12 feedback points, with the GitHub issue for each (#366 to #377), are on [[Stakeholder and User Feedback]].

### Action items
- [ ] Decide how to support other stations. Samuel suggested a small map drawer in place of next sprint's field data collection; Priyesh suggested importing maps from a standard format. For Iteration 5 the team keeps the existing issues (Priyesh, Nov 16).
- [x] Use the stakeholder feedback in the Release 1 presentation (Amanda)
- [ ] Follow up with the government contact

## 2026-11-15: Release 1 presentation recording

**Format:** Zoom, 7:00 p.m. (recorded)
**Attendance:** Samuel, Priyesh, Amanda
**Note taker:** Recording (shared by Samuel)

### Notes
- Recorded the Release 1 presentation live together instead of merging separate recordings, to keep the timing right. Priyesh's demo video plays during the demo part.
- The first Zoom link stopped working partway through, so the call restarted on a new link. The recording finished close to the time limit.
- The recording was shared in the 490 channel the same night.

### Action items
- [x] Samuel to add the demo and presentation links to the README (PRs #347 and #348, Nov 17)

## 2026-11-16: Iteration 5 plan

**Format:** Zoom
**Attendance:** Not recorded

### Notes
- Priyesh posted the Iteration 5 plan and dependency graph (due Dec 1). It is a bigger push before exam season, and everyone was preassigned a coding block based on their [LLL] issue.
- The stakeholder feedback from Nov 13 will be looked at later. For this iteration the team sticks with the existing issues.
- Christopher's two late PRs (#341, #342) were moved into Iteration 5.
- Priyesh asked everyone (Nov 15) to add one or two cards to the Sprint 2 to 4 retrospective boards, since only Samuel had been adding to them.

### Release 1 wrap-up
- Every member needs an [LLL] issue on the Release 1 milestone. Christopher added #388 and #389, and Derek added #395 that night.
- Add the missing git tags and publish the Release 1 GitHub release with the summary, velocity, contractor estimate, retrospective and per-person breakdown, then point the README's release notes link to it.
- Reminder: each iteration's rows can only list work merged or written within that iteration, since the TAs check dates against the deadlines.
- Samuel asked whether AI disclosures need a prompt link, as in the course outline's example. Not decided.

### Action items
- [x] Merge PRs #341 to #344 (merged Nov 17)
- [ ] Everyone adds cards to the retrospective boards (the Iteration 5 board is still mostly one person)
- [x] Christopher and Derek create their [LLL] issues
- [x] Samuel to publish Release 1 and set the release tag (Nov 17)
- [ ] Decide whether AI disclosures need prompt links

## 2026-11-22: Iteration 5 check-in

**Format:** Zoom
**Attendance:** Not recorded

### Notes
- Priyesh checked that everyone's Iteration 5 tasks are doable by Dec 1. Amanda can do the tasks that aren't blocked by block 9 first; Samuel planned his for Tuesday.
- Documentation and setup sign-ups go in the "SOEN490 Stuff to Do" sheet, and the Iteration 5 doc stays the coding task breakdown. Samuel updated the S5 tab.
- About 128 issues are left, plus about 27 more to add. At this pace the project should be done by the end of February.
- Agreed to add the grilling skill Samuel shared on Nov 20, and to make a project handbook during the code cleanup after this iteration so everyone understands the code.
- CI takes over 15 minutes. Priyesh will look at speeding it up.

### Action items
- [x] Samuel to add the grilling skill and AGENTS.md (PR #417, Nov 23)
- [ ] Write the project handbook during the cleanup
- [ ] Speed up CI

## 2026-11-30: Release 1

**Format:** Zoom
**Attendance:** Priyesh, Gur, Mustafa, Derek, Lucas, Samuel; others not recorded

### Notes
- Release 1 grade: 68.28/85 (80%). Almost all the lost marks were for documentation we didn't write, not for the code. For Release 2 we address all the feedback and go through the grading checklist for documentation alongside the code.
- The professor's repository access was changed from read to write, and Priyesh replied to his email.
- Priyesh posted a poll on who is available for the next iteration (due Dec 15). It will be less code heavy, and each person's tasks won't depend on anyone else's.
- Unfinished Iteration 5 tasks can carry over to the next iteration. Derek and Lucas have tasks to carry over. Mustafa can help with code after Dec 10.
- Christopher's eight PRs from Nov 29 (#434, #440 to #446) need reviews. Amanda is reviewing them, and Priyesh will address the comments before they are merged.

### Action items
- [ ] Everyone votes in the availability poll
- [ ] Review and merge PRs #434 and #440 to #446
- [ ] Go through the Release 1 feedback and give each documentation item an owner

## 2026-12-05: Iteration 6 check-in

**Format:** Not recorded
**Attendance:** Everyone

### Notes
- On Dec 1, three stacked branches didn't reach main, and Amanda had to re-land them in #487 and #488 (merged Dec 2). From now on, stacked PRs are merged in dependency order, base branch first.
- Discussed turning on GitHub's "Automatically delete head branches". It goes on once we've checked it doesn't break active stacked PRs.
- Review rules have drifted (approval only; two approvals and two comments; a second reviewer over the size limit). The standard rules get written down in the repository instead of decided per PR, and PRs over the size limit still need an extra reviewer.
- Dependabot PRs keep failing CI until someone fixes them by hand. Priyesh fixed #505 (lock-file rename) and #506 (Recharts test fixture). Dependabot PRs are now part of the normal review workflow, and a CI failure from a dependency update is looked into and written up before merging, so the work doesn't keep falling on Priyesh.
- CI still takes 15 minutes or more (raised Nov 22).
- First Release 1 feedback fixes merged today: #490 (rate limiting) and #492 (unused modules). The rest are tracked in the Release 1 feedback sheet.

### Action items
- [ ] Amanda to document the merge order for stacked PRs (Dec 9)
- [ ] Priyesh to check and turn on automatic head-branch deletion (Dec 9)
- [ ] Amanda and Priyesh to write down the standard PR approval rules (Dec 11)
- [ ] Priyesh to write a short checklist for Dependabot PRs (Dec 12)
- [ ] Amanda to set up a rotation for reviewing Dependabot PRs (Dec 12)
- [ ] Lucas to find the CI jobs that push runs past 15 minutes (Dec 16)
- [ ] Find tests to run in parallel and CI steps to remove (next sprint)

## 2026-12-16: Iteration 6 wrap-up

**Format:** Not recorded
**Attendance:** Everyone

### Notes
- Release 1 feedback fixes went in as separate PRs: #490 and #492 (Dec 5), #522 and #524 (Dec 10), #530 and #534 (Dec 13). On Dec 13 Priyesh said everything should be resolved and asked everyone to recheck with Claude. One shared pass over the feedback sheet would have confirmed it once instead of everyone checking separately.
- The Release 1 feedback sheet is the single source of truth. Before calling feedback resolved, we review it together, checking each fix against the original feedback and not just that its PR merged.
- Keyed random draws gave different results on Apple Silicon than on Linux and Windows (found Dec 14; fixed in #544, merged Dec 15). It came up the same week as the paired replications and confidence intervals, so it should have been shared sooner. Platform-dependent behaviour gets announced to everyone working on related analyses, and results from different operating systems aren't compared until that's been checked.
- Stacked PRs came up again: #512 is still stacked on #511's branch, so it waits on #511 to merge. #549 and #550 were stacked too, but both were merged into main in order.
- Christopher's review comments on #511 and #512 went about a week without answers, and his Dec 15 message asking if anyone needed help came right at the deadline. Amanda was also blocked by his PRs in Iteration 5. Blockers get raised as soon as they come up, PR authors answer review comments promptly or say when they need more time, and one-on-ones will be used to catch problems early.

### Action items
- [ ] Everyone to check the Release 1 feedback sheet and confirm every item is resolved (Dec 17)
- [ ] Priyesh to add each item's PR link and status to the sheet (Dec 17)
- [ ] Amanda to book a 15-minute feedback review at the midpoint of each sprint (next sprint)
- [ ] Lucas to confirm `.claude/CLAUDE.md` matches the agreed rules (Dec 18)
- [ ] Priyesh to confirm the cause of the keyed draw difference is covered by #544 (Dec 19)
- [ ] Lucas to write up the platform difference and how it affects results (Dec 19)
- [ ] Amanda and Lucas to rerun the affected paired replications and confidence intervals (Dec 22)
- [ ] Agree on how to announce reproducibility issues (next sprint)
- [ ] Amanda to hold a one-on-one with Christopher about blockers (Dec 17)
- [ ] Christopher to answer the remaining comments on #511 and #512 (Dec 17; Christopher pushed review fixes to both on Dec 16, and both are still open)
- [ ] Amanda and Christopher to agree on response times for reviews and blockers (Dec 18)
- [ ] Add a quick blocker check to stand-ups (next sprint)
