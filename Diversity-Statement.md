# Diversity Statement

TransitSync helps transit planners decide whether holding a train at an interchange is worth it. A hold always helps one group of riders and costs another, so equity is part of the model itself, not only of how results are shown. This page lists who could be left out or harmed, what the design already does about it (with links to the code), what is planned, and how the choices are checked.

## Who could be left out or harmed

| Group | Why they are at risk |
|---|---|
| Riders who need more time to transfer: reduced mobility, strollers or luggage, older riders, people new to the station | A hold sized for an average walker can end just before they reach the platform |
| Riders already on the held train | Every second of hold delays all of them, and they did not choose it |
| Riders further along the line | A held train can push back the trains behind it and the stops after it |
| People reading the results who are not transit experts | Jargon ("headway"), unexplained symbols and colour-only cues can hide what a result means |
| French-speaking users | The interface is in English only |

## What the design already does

| Measure | Who it protects | Where |
|---|---|---|
| The cost of every hold counts the riders on board (load times delay) and the delay passed on downstream, in passenger-seconds, next to the benefit to transferring riders. A hold is only chosen when the benefit is larger | Riders on the held train and further along the line | Break-even rule in [`simulator/control/break_even.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/control/break_even.py) and [`downstream.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/control/downstream.py), from [Mathematical Foundations](Mathematical-Foundations) section 1 |
| Operating rules applied by the simulator, never by the strategies: a hold is cut to the maximum (300 s by default), a hold that would bring two trains closer than the minimum gap (60 s) is refused, and a hold is refused when every transferring group it would wait for came off a train that was itself held (one-hop rule) | Riders on board and downstream: no train is held without limit, and delays do not cascade along the line | [`simulator/control/rules.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/control/rules.py), `OperatingRulesConfig` in [`simulator/control/settings.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/control/settings.py), one-hop fix [#508](https://github.com/team-exception-handlers/TransitSync/pull/508) |
| Each rider's walking time is drawn from a spread with a long tail (a minimum time plus an exponential part), not one typical walking time | Slower walkers are part of every run | [`simulator/engine/walking_sampler.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/engine/walking_sampler.py) |
| The comparison matches each rider across the holding and no-holding runs and counts who is better off, worse off or unchanged | An improvement in the average cannot hide the riders who lose | [`api/passenger_split.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/api/passenger_split.py) ([#418](https://github.com/team-exception-handlers/TransitSync/pull/418)) |
| The connection-time histogram shows the whole spread with percentile markers, not only the mean | Long waits in the tail stay visible | [`web/src/components/connection-histogram.tsx`](https://github.com/team-exception-handlers/TransitSync/blob/main/web/src/components/connection-histogram.tsx) ([#481](https://github.com/team-exception-handlers/TransitSync/pull/481)) |
| The sensitivity analysis shows how the successful connection rate changes when walking time, transfer volume or onboard load change | Shows whether a recommendation still holds for slower walkers or fuller trains | [`api/sensitivity_analysis.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/api/sensitivity_analysis.py) ([#514](https://github.com/team-exception-handlers/TransitSync/pull/514)) |
| The Sources screen labels each input as measured, published, estimated or assumed | Users see which numbers are uncertain before they trust a result | [`config/parameter_provenance.json`](https://github.com/team-exception-handlers/TransitSync/blob/main/config/parameter_provenance.json), [`web/src/components/sources-view.tsx`](https://github.com/team-exception-handlers/TransitSync/blob/main/web/src/components/sources-view.tsx) (US-7.1) |
| Passenger states on the station view differ by shape as well as colour: outlined square for queued, ringed circle for waiting, filled triangle for boarding | Users who cannot tell the colours apart | [`web/src/components/station-canvas.tsx`](https://github.com/team-exception-handlers/TransitSync/blob/main/web/src/components/station-canvas.tsx) |
| Native buttons, inputs and selects, the current screen marked with `aria-current`, and screen-reader text on the timeline's mode-switch markers | Keyboard and screen-reader users | [`web/src/app.tsx`](https://github.com/team-exception-handlers/TransitSync/blob/main/web/src/app.tsx), [`web/src/components/playback-timeline.tsx`](https://github.com/team-exception-handlers/TransitSync/blob/main/web/src/components/playback-timeline.tsx) |
| Passengers are synthetic: generated from counts and distributions, never from data about real people. The app has no accounts and collects no personal data | Everyone: no rider can be identified | [Legal and Ethical Issues](Legal-and-Ethical-Issues#privacy) |

## Planned, from user feedback

The Release 1 feedback sessions ([Stakeholder and User Feedback](Stakeholder-and-User-Feedback)) showed that most problems were about explaining the screen to people who are not transit experts. Each point became an issue:

| Issue | Change | Who it helps |
|---|---|---|
| [#371](https://github.com/team-exception-handlers/TransitSync/issues/371) | Different walking speeds by rider type (strollers, older riders) | Riders who need more time |
| [#378](https://github.com/team-exception-handlers/TransitSync/issues/378) | A legend for passengers and trains | New users, colour-blind users |
| [#379](https://github.com/team-exception-handlers/TransitSync/issues/379) | Plain-language terms, such as "time until the next train" instead of "headway" | Non-experts |
| [#384](https://github.com/team-exception-handlers/TransitSync/issues/384) | Larger buttons on laptop screens | Users with less precise pointing |
| [#385](https://github.com/team-exception-handlers/TransitSync/issues/385) | A one-line description under each strategy | Non-experts |
| [#367](https://github.com/team-exception-handlers/TransitSync/issues/367) | A warning that the hold limits are illustrative, not safety-calibrated | Anyone who might act on a result |

A French interface is not planned yet and has no issue. For a Montreal tool this is a real gap, so it is recorded here.

## How the choices are checked

- **Tests of the rules that protect riders:** `test_max_hold_exceeded_clamps_when_configured` in [`tests/simulator/control/test_rules.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/tests/simulator/control/test_rules.py); `test_chosen_hold_is_never_beaten_and_stays_in_range`, a Hypothesis property test in [`test_hold_search.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/tests/simulator/control/test_hold_search.py); and `test_green_hold_is_refused_only_for_a_held_feeders_transfers`, a full run in [`test_one_hop_run.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/tests/simulator/control/test_one_hop_run.py)
- **Tests of the better-off and worse-off split:** `test_threshold_boundaries` in [`tests/api/test_passenger_split.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/tests/api/test_passenger_split.py)
- **Feedback sessions:** each one records who took part and what they said, and opens one issue per point. Release 1 had the stakeholder demo (13 Nov 2026) and five student testers (14 and 15 Nov 2026). The Release 2 session is planned with transit-planning contacts

AI acknowledgement: drafted with Claude, reviewed and edited by Priyesh
