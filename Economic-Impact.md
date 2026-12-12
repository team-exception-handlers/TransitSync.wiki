# Economic Impact

TransitSync is free, open-source software under the MIT licence, so it does not earn money. Its economic value is riders' time. It shows transit planners at the STM and CDPQ Infra whether holding a train at an interchange saves riders more time than it costs, before anything is tried on the real network. This page measures that time with the simulator, turns it into dollars with a published Canadian value of time, and compares the result with the price of a train and with the cost of building TransitSync.

Terms used on this page:
- A *hold* keeps a train at the platform a little longer so that riders walking from the other line can board
- A *missed connection* is a transferring rider who reaches the platform after their train has left
- A *passenger-hour* is one hour of one rider's time. 60 riders who each wait one minute longer add up to one passenger-hour
- The *value of time* is the dollar amount transport agencies use to price one passenger-hour in a cost-benefit study

## Who benefits

| Who | How |
|---|---|
| Planners at the STM and CDPQ Infra | Compare holding rules in a simulation instead of a field trial, with no disruption to service |
| Transferring riders | Fewer missed connections and shorter waits, if a rule that passes the comparison is adopted |
| Riders already on board | The hold cap, the one-hop rule and the break-even check limit how long they are kept, and the comparison shows their cost next to the gain |
| Taxpayers | The trains already bought are used better before more are bought |

## What holding changes in the simulator

Each interchange was simulated for a full weekday (05:30 to 02:00, timetable of Monday 5 October 2026) twice: once with Connection protection and once with no holding. Both runs use the same random numbers (*common random numbers*), so holding is the only difference between them. The runs use the default scenario values: 60 transferring riders for each train arrival, 300 riders on board each train and a mean walk of 120 s. All three are labelled "assumed" in [`config/parameter_provenance.json`](https://github.com/team-exception-handlers/TransitSync/blob/main/config/parameter_provenance.json), because real counts are not public yet. One replication with the scenario's own seed, run on 10 Dec 2026 on main (`4851051`).

| Per weekday | Gare Centrale / Bonaventure | McGill | Édouard-Montpetit | Three interchanges |
|---|---:|---:|---:|---:|
| Transferring riders simulated | 17,865 | 17,715 | 17,942 | 53,522 |
| Holds (average length) | 36 (51 s) | 34 (56 s) | 32 (51 s) | 102 (52 s) |
| Missed connections, no holding | 7,907 | 7,161 | 5,664 | 20,732 |
| Missed connections, with holding | 6,472 | 5,822 | 4,583 | 16,877 |
| Change in missed connections | -18.1% | -18.7% | -19.1% | -18.6% |
| Average transfer time, no holding to holding | 258 to 234 s | 257 to 234 s | 280 to 258 s | |
| Riders better off / worse off / unaffected | 1,452 / 1,251 / 14,792 | 1,358 / 991 / 14,968 | 1,094 / 1,134 / 15,267 | 3,904 / 3,376 / 45,027 |
| Time gained by riders better off (passenger-hours) | 114.6 | 103.6 | 100.5 | 318.7 |
| Time lost by riders worse off (passenger-hours) | 23.0 | 21.9 | 24.4 | 69.4 |
| Delay to riders on held trains, estimated (passenger-hours) | 152.1 | 157.5 | 136.3 | 445.8 |

How to read the table:
- Better off and worse off compare when each rider left the interchange in the two runs ([`api/passenger_split.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/api/passenger_split.py), [#284](https://github.com/team-exception-handlers/TransitSync/issues/284)). A change of 30 s or less counts as unaffected. 1,215 riders could not be compared (missing from one run, or still waiting at the end of both) and are left out
- A rider who is better off gains about 4.5 to 5.5 minutes on average, because they catch the held train instead of waiting for the next one. A rider who is worse off loses about 1 to 1.5 minutes on average
- The simulator follows every transferring rider one by one, but the riders already on a train are only a count. Their delay is estimated the way the decision engine estimates it ([Mathematical Foundations](Mathematical-Foundations), section 1): hold length × 300 riders on board. Riders waiting further down the line for a held train are not counted

## Turning time into dollars

In clock time, holding costs more than it gains. The riders kept on held trains lose 445.8 passenger-hours a weekday, while the transferring riders gain 249.3 (318.7 gained minus 69.4 lost). Holding can still come out ahead because riders mind waiting on a platform more than riding, so cost-benefit studies give waiting time a *weight* above riding time:
- The decision engine counts one minute of waiting as 2.0 minutes of riding ([`DEFAULT_W_WAIT` in `simulator/control/break_even.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/control/break_even.py)), until a rider survey sets the ratio
- Metrolinx, the transit agency for the Toronto and Hamilton area, uses 2.5 for waiting, 2.0 for walking and 1.0 for riding, and prices one weighted hour at $18.79 in 2021 dollars ([Business Case Guidance, Volume 2](https://assets.metrolinx.com/image/upload/v1663237565/Documents/Metrolinx/Metrolinx-Business-Case-Guidance-Volume-2.pdf), Table 5.35). It is used here as the Canadian reference value

Net weighted time = weight × (time gained - time lost by transferring riders) - delay to riders on board. The time lost by worse-off riders is weighted as waiting time too, which if anything understates the result. Dollars per year = net weighted time × $18.79 × 250 weekdays. Weekends and holidays are left out.

| Waiting weight | Bonaventure | McGill | Édouard-Montpetit | Three interchanges, per weekday | Three interchanges, per year |
|---|---:|---:|---:|---:|---:|
| 1.0 (waiting counts the same as riding) | -60.5 h | -75.9 h | -60.1 h | -196.5 h | about -$923,000 |
| 2.0 (decision engine) | +31.0 h | +5.8 h | +16.0 h | +52.8 h | about $248,000 |
| 2.5 (Metrolinx) | +76.8 h | +46.6 h | +54.0 h | +177.4 h | about $833,000 |

Holding breaks even at a waiting weight of about 1.8 overall: 1.66 at Bonaventure, 1.93 at McGill and 1.79 at Édouard-Montpetit. Put simply, holding is worth it only if riders feel that a minute of waiting is worse than about 1.8 minutes of riding. McGill is the closest call. This trade-off is what TransitSync is built to show, and it is why the weight is a configuration value (`weights` in [`simulator/control/settings.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/control/settings.py)) rather than a fixed number.

## Compared with buying trains

At the [stakeholder meeting on November 13, 2026](Stakeholder-and-User-Feedback#stakeholder-meeting-november-13-2026), Dr. Amador Jimenez put a second-hand train at about $15 million and asked how the shorter connections compare with adding vehicles ([#375](https://github.com/team-exception-handlers/TransitSync/issues/375)). This section answers it in two ways: how many trains it would take to give transferring riders the same shorter transfers without holding, and how the yearly value of holding compares with one train.

### Equivalent service level

The *headway* is the time between two trains at a platform. Without holding, a transferring rider waits on average about half a headway, so running trains more often also shortens transfers. To find how much more often, the no-holding day was run again at each interchange with the metro direction that riders transfer onto set to an even headway, from 150 s to 360 s in 30 s steps (the train frequency setting, `train_headway_s`). The average transfer time, from stepping off the REM to boarding the metro, rose almost in a straight line: about 0.49 s for each extra second of headway, with R² of 0.998 at every interchange. Reading the no-holding and holding results off that line gives the even headway each one is worth:

| | Bonaventure (orange line) | McGill (green line) | Édouard-Montpetit (blue line) | Three lines |
|---|---:|---:|---:|---:|
| Average transfer time, no holding to holding | 258 to 234 s | 257 to 234 s | 280 to 258 s | |
| Even headway with the same transfer time, no holding to holding | 329 to 281 s | 323 to 277 s | 373 to 331 s | |
| More frequent service that matches holding | 17.3% | 16.5% | 12.8% | |
| Trains assigned to the line | 45 | 39 | 18 | 102 |
| Extra trains for the same increase | 7.8 | 6.4 | 2.3 | 16.5 |
| At $15 million each | $116.7 million | $96.5 million | $34.7 million | $247.8 million |

For riders transferring from the REM, holding shortens transfers about as much as 16 to 17 extra metro trains would, worth about $250 million second-hand, without buying any. This comparison has limits:
- More trains would shorten the wait of every rider on these lines, not only riders coming from the REM at one station, and they would delay no one. Holding helps only the transferring riders, and the riders already on board pay for it (445.8 passenger-hours a weekday in clock time, see above). The figure is what the transfer gain alone would cost through vehicles, not the full value of more trains
- The extra trains scale each line's whole fleet by the same percentage. The fleets are the rolling stock assigned to each line in the French Wikipedia articles on the [green](https://fr.wikipedia.org/wiki/Ligne_verte_du_m%C3%A9tro_de_Montr%C3%A9al), [orange](https://fr.wikipedia.org/wiki/Ligne_orange_du_m%C3%A9tro_de_Montr%C3%A9al) and [blue](https://fr.wikipedia.org/wiki/Ligne_bleue_du_m%C3%A9tro_de_Montr%C3%A9al) lines (read 10 Dec 2026), and they include spare trains. Blue line trains have 6 cars and the others 9, but all are priced at the same $15 million. More trains would also need drivers and room on the line
- The even-headway runs re-time only the direction riders transfer onto. At Édouard-Montpetit, the no-holding timetable is worth 373 s, just past the longest headway that was run (360 s), so it is read from the straight line

### Yearly value against one train

- At the engine's weight, the net simulated savings at the three interchanges are worth about $248,000 a year, so one second-hand train costs as much as about 60 years of them. At the Metrolinx weight it is about 18 years
- The two comparisons differ because of the riders on board. In transfer time alone, holding is worth many trains, but most of that gain is paid back by the riders kept on held trains, so its net value is small. Measuring that trade-off is what TransitSync is for
- Holding needs no new vehicles or track, so it can be tried first, and tried in simulation. It does not add seats, so it is no replacement for more trains when trains are full

## Cost of building TransitSync

The contractor estimates in the [Sprint Summaries](Sprint-Summaries) add up to 499.5 hours for Sprints 1 to 5, at a junior contractor rate of $50 an hour: $24,975. Running costs are on the [Budget](Budget) page.

If a holding rule like this one were adopted and the simulated savings held in practice, $24,975 would equal about 25 weekdays of savings at the engine's weight, or about 7.5 at the Metrolinx weight. TransitSync itself saves nothing on the network. Its value is that the check above happens before a field trial, and that a rule which fails the check, as holding does here at a weight of 1.0, is never tried on riders.

## Ridership and fares

Better connections can attract riders and fare revenue over time. This page does not estimate that, because it needs data on how riders respond to shorter transfers. For scale, the REM carried about 78,000 journeys a weekday in spring 2026 ([Railway PRO, 19 May 2026](https://www.railwaypro.com/wp/a-new-section-of-rem-montreal-inaugurated/)).

## Limits of these figures

- The transfer volume, the load on board and the walking time are assumed. The runs assume about 53,500 transfers a weekday at the three interchanges, about two thirds of all REM journeys, so the real volume is probably lower. The figures should be computed again with counts from the field pilots ([#95](https://github.com/team-exception-handlers/TransitSync/issues/95))
- One weekday timetable and one replication. More replications, with different seeds, would give a range instead of a single number
- Riders waiting at later stations for a held train are not counted, and neither is time a held train makes up later in its trip
- The figures come from Connection protection only. The other strategies hold differently
- Values are in 2021 dollars and are not adjusted for inflation

## How to compute these figures again

For each connection (`gare_centrale_bonaventure-rem-orange`, `mcgill-rem-green`, `edouard_montpetit-rem-blue`), call `run_comparison` in [`api/simulation_comparison.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/api/simulation_comparison.py) with `SimulationRunRequest(connection_id=..., strategy="connection_protection", run_length="full_day")`. This is the comparison behind `POST /simulation/comparison`, called directly because a full-day comparison takes longer than the API's 120 s limit on a laptop (see [Performance](Performance)). The response gives `passenger_split` (riders better and worse off and their time), the missed connections and average transfer time of both runs, and the holds in each run's decisions. Each connection takes about 2.5 minutes on the laptop described on the Performance page.

For the equivalent service level, call `SimulationRunService.run_without_cache` in [`api/simulation_run.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/api/simulation_run.py) with `strategy="no_control"`, `run_length="full_day"` and `train_headway_s` from 150 to 360 in steps of 30 (the setting's range is 120 to 600), plus one run without `train_headway_s`, which must give the same no-holding numbers as the comparison. Fit average transfer time against headway with a straight line (least squares), then read off the headway for the no-holding and holding transfer times. The 27 runs took about 13 minutes with the three interchanges in parallel. Fleet sizes are on the French Wikipedia pages linked above.

AI acknowledgement: drafted with Claude, reviewed and edited by Priyesh
