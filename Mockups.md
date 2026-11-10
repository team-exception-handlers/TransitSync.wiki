- [Release 1 mockups](#release-1-mockups)
- [Release 2 mockups](#release-2-mockups)
---

## Release 1 mockups

**Release 1:** Iteration 4, due November 17, 2026. Feature: Watching a Station.
**Issue:** [#150](https://github.com/team-exception-handlers/TransitSync/issues/150) (Task 3.1.7 - Create UI mockups for the station view)

### How we made them

1. **Figma first.** We sketched the Release 1 screens in Figma: [TransitSync Release 1 Mockups (Figma)](https://www.figma.com/design/AESv3erIYN3jdNMMVVelEB/TransitSync-Release-1-Mockups?m=auto&t=BAZPN4VWQ5UvJFKm-1).
2. **Then Claude.** We used the Figma mockups as the starting point for interactive mockups made with Claude: [TransitSync Release 1 Mockups (Claude)](https://claude.ai/artifact/SUAk5zA9NLygsEwxAbMYRX#page-dcb81aee8d83). These can be clicked through: the connection selector, play/pause, rewind and the speed buttons all work, and the station view animates.

The Claude file has the three Release 1 screens and a feature coverage board that maps every epic to its screen and release.

### Release 1 screens

All three screens share the same layout so every front-end task builds toward one screen: a connection bar along the top, a sidebar, the main view, and a playback bar along the bottom. Sidebar items for later releases (Compare, Scenario setup, Results, Sources, Sensitivity, Saved scenarios, Overview and help) are greyed out and tagged R2 or LATER, so their place is already reserved.

#### 1. Choose a connection (no run loaded)

- Three cards, one per REM–Metro connection: Gare Centrale ↔ Bonaventure (Orange), McGill (Green) and Édouard-Montpetit (Blue). Each card lists the REM and metro directions and the simulated run (07:00–08:00, weekday AM peak).
- A schematic map showing where the REM crosses each metro line.
- Playback controls are disabled until a connection is chosen.

<img width="1029" height="645" alt="Screenshot 2026-11-01 at 3 23 00 PM" src="https://github.com/user-attachments/assets/d18ed591-f9a9-4111-85c9-c016b610a163" />

#### 2. Station view, playing

- A station schematic for the selected connection: REM platform, escalators, transfer corridor, paid-area passage (60 passengers/min), stairs and metro platform.
- One dot per passenger, coloured by state: walking, queued, waiting, boarding or missed connection.
- The arriving REM train with how many people got off, and the metro train with its load and current hold (for example HOLD 14 / 20 s).
- A side panel with the simulation clock, passenger counts, the next trains, and a read-only decision log of holds (HOLD, NO HOLD, CLAMPED) with the gain and cost behind each one.
- A playback bar with rewind 30 s, play/pause, a timeline marked with REM arrivals, metro departures and holds, and speeds of 0.5×, 1×, 2× and 10×.

<img width="890" height="642" alt="Screenshot 2026-11-01 at 3 35 50 PM" src="https://github.com/user-attachments/assets/6224607b-0295-48df-afc4-3994e7965f6e" />


#### 3. Paused at a busy station, clamped hold

- The McGill connection paused during a busy pulse (486 passengers). The map draws a fixed sample of 120 passengers, while the counts in the side panel stay exact.
- A selected passenger (#4211) is highlighted, with their trip, current state and whether they make the metro (here they miss by about 20 s even with the hold).
- The decision log expands a clamped hold: the break-even asked for 60 s, but the operating rules allow at most 45 s.
- A "Back to" button returns to where playback was before rewinding.

<img width="799" height="643" alt="Screenshot 2026-11-01 at 3 32 25 PM" src="https://github.com/user-attachments/assets/7bdd0028-d96e-4836-a855-6e009109be21" />

### User stories covered

| Screen element | User stories |
|---|---|
| Station view: passenger transfers on the map | US-3.1 |
| Connection picker | US-3.2 |
| Playback controls (play, pause, rewind) | US-3.3 |
| Speed control (0.5×, 1×, 2×, 10×) | US-3.4 |
| Decision log (read-only in Release 1) | US-2.1, US-2.2, US-2.4, US-2.5 |
| Passenger dots, train load, left-behind passengers | US-1.3, US-1.4 |

---

## Release 2 mockups

**Release 2:** Iteration 8, due February 5, 2027. Features: Changing Simulation Parameters, and Sources and Confidence Levels.
**Issue:** [#216](https://github.com/team-exception-handlers/TransitSync/issues/216) (Task 5.1.10 - Create UI mockups for scenario setup and sources)

### How we made them

1. **Built on Release 1.** We started from copies of the Release 1 mockups, so each release has its own link and the Release 1 screens stay as they were.
2. **Claude.** We added the Release 2 screens to the interactive mockups made with Claude: [TransitSync Release 2 Mockups (Claude)](https://claude.ai/artifact/Rrx1fbhFC1WgC5nFxmzSAJ). The scenario setup and sources screens can be clicked through: the sliders move, the time-of-day presets fill in values, the help buttons open, and the sources table can be filtered by label and expanded row by row.
3. **Figma.** We added the same screens to Figma: [TransitSync Release 2 Mockups (Figma)](https://www.figma.com/design/CAsiI2QKF3ZQY2eG7mjWOa). In present mode, the sidebar, "Run with these conditions", the source links and "Edit" take you between screens.

Both files keep the Release 1 screens, add a Release 2 row of three screens, and update the feature coverage board so it shows which epics land in Release 2.

### Release 2 screens

The layout is the same as Release 1. Scenario setup and Sources are now active in the sidebar; Compare, Results, Sensitivity, Saved scenarios and Overview and help are still tagged LATER.

#### 1. Scenario setup: parameters, presets and validation

- Sliders for transfer volume, metro frequency (headway), onboard passenger load, walking time from the REM to the metro, and maximum hold. Each slider stops at its allowed minimum and maximum, which are shown under it.
- Every value shows its label (Measured, Published, Estimated or Assumed) and its source, with a link to the Sources screen.
- Time-of-day presets (Early, AM peak, Midday, PM peak, Evening) fill in every value at once. The selected preset and its hours are shown under the buttons.
- Values changed from the preset are marked "changed" and can be reset one at a time. If you pick a different preset after changing values, the screen asks first before replacing them.
- A side panel compares this run with the preset and runs checks before running. Here, a walking time of 0:50 is allowed but flagged because it is below the fastest walk the team measured (1:05).
- A help button on each parameter explains what it means (open here for maximum hold).
- The maximum hold control is the same one the decision engine uses (US-2.4).

<img width="814" height="642" alt="Screenshot 2026-11-10 at 2 00 27 PM" src="https://github.com/user-attachments/assets/aff79304-6ac7-43d8-a0ee-5d8d892d7ad9" />

#### 2. Sources and confidence

- A short definition of each label: Measured (counted or timed by the team), Published (STM or REM data such as GTFS), Estimated (worked out from related data), Assumed (a modelling choice waiting on stakeholder confirmation).
- A table of every simulation input with the value used in this run, its label, its source and when it was last updated. Values changed in setup are marked "edited".
- The table can be filtered by label, and each row opens to show how the value was found, where it appears in the app, and a link to the source.
- An input with no recorded source (passage capacity here) is shown in orange as "No source recorded yet", so missing sources are easy to spot.

<img width="925" height="641" alt="Screenshot 2026-11-10 at 2 01 38 PM" src="https://github.com/user-attachments/assets/822dcbef-91d5-4a48-90bb-1abae4323ac6" />


#### 3. Station view, running with changed conditions

- The Release 1 station view, now with a "Run conditions" panel listing every value used in this run with its label. Values changed from the preset are marked, and the walking-time warning carries over from setup.
- "Edit" goes back to scenario setup, and "Where these values come from" opens the Sources screen.
- Labels also appear where values are shown elsewhere: on the paid-area passage capacity on the map and on the maximum hold in the decision log.
- The playback bar shows which preset was used and how many values were changed (AM peak · 2 changed).

<img width="673" height="643" alt="Screenshot 2026-11-10 at 2 03 22 PM" src="https://github.com/user-attachments/assets/de1b3227-031a-46e4-9b4e-ecacaad70b5a" />

### User stories covered

| Screen element | User stories |
|---|---|
| Parameter sliders with limits and warnings | US-5.1 |
| Maximum hold control (shared with the decision engine) | US-5.1, US-2.4 |
| Time-of-day presets and the comparison with the preset | US-5.2 |
| Measured / Published / Estimated / Assumed labels on every value | US-7.1 |
| Sources table, source details, missing-source state | US-7.2 |

Results shown as ranges (US-7.3) are not in Release 2. They need the low and high runs from sensitivity analysis (Epic 9), so they stay in the final release.