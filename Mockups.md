- [Release 1 mockups](#release-1-mockups)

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
