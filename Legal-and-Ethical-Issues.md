# Legal and Ethical Issues

TransitSync is an academic research prototype that simulates whether holding trains for REM–Metro transfers could improve passenger travel times. It does not control real transit infrastructure and must not be used as an operational train-control system.

## Agreements and documents

- **Software licence:** [MIT License](https://github.com/team-exception-handlers/TransitSync/blob/main/LICENSE). Its "as is" clause disclaims any warranty and limits the authors' liability, which meets the course's requirement for a liability limitation clause in the software licence
- **Signed stakeholder agreement:** signed with our stakeholder, Dr. Luis Amador Jimenez, before the 6 October 2026 deadline ([#114](https://github.com/team-exception-handlers/TransitSync/issues/114)). The signed copy is kept by the team and is not published here because it contains signatures
- **NDA:** none was signed. The project uses only public data

## Data licences

| Data | Licence | How it is credited |
|---|---|---|
| REM schedules (GTFS) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | Credit line in the [README](https://github.com/team-exception-handlers/TransitSync#data-credit), and on the REM schedule badge in the app ([#313](https://github.com/team-exception-handlers/TransitSync/issues/313)) |
| STM schedules (GTFS) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | Credit line in the README, and on the STM schedule badge in the app |

CC BY 4.0 allows the data to be copied and changed as long as the source is credited and the changes are indicated. Both credit lines say that the data was processed and modified for this project. GTFS (General Transit Feed Specification) is the standard format agencies use to publish schedules. The licences of the libraries the project uses are listed on [Library Comparisons](Library-Comparisons).

## Privacy

- The app has no accounts, collects no personal information and does not track its users (no analytics)
- Passengers in the simulation are synthetic. They are generated from published schedules, counts and distributions, never from data about real riders
- Feedback sessions record what each participant tried and said. Participants are covered by the [User Consent and License Agreement](User-Consent-and-License-Agreement)
- The database connection string and keys stay in `.env`, never in the repository (see [Security](Security))

## Accessibility and equity

The measures already in the design and the planned ones are on the [Diversity Statement](Diversity-Statement) page, each with a link to its code or issue. In short:
- Slower walkers are part of every run: walking times are drawn from a spread with a long tail
- Passenger states differ by shape as well as colour, and the interface uses native controls with screen-reader text
- Planned from user feedback: walking speeds by rider type ([#371](https://github.com/team-exception-handlers/TransitSync/issues/371)), a legend ([#378](https://github.com/team-exception-handlers/TransitSync/issues/378)), plain-language terms ([#379](https://github.com/team-exception-handlers/TransitSync/issues/379)) and larger buttons ([#384](https://github.com/team-exception-handlers/TransitSync/issues/384))

## Fairness between rider groups

A hold helps transferring riders, but it delays everyone on board and can delay riders further along the line. TransitSync weighs both in the same unit, passenger-seconds, before any hold. Holds are also limited by operating rules that the strategies cannot bypass: a maximum hold, a minimum gap between trains and the one-hop rule. Results report how many riders are better off and how many are worse off, not only the average. Details and code links are on the [Diversity Statement](Diversity-Statement#what-the-design-already-does).

Some inputs are estimated or assumed, so results may not represent every rider or operating condition equally. The Sources screen labels each input as measured, published, estimated or assumed (US-7.1), so users can judge how far to trust a result.

## Incorrect recommendations

Results can be wrong because of incomplete data, assumptions, prediction errors, or conditions the model leaves out, such as real station geometry ([#369](https://github.com/team-exception-handlers/TransitSync/issues/369)) or shared-track operation ([#373](https://github.com/team-exception-handlers/TransitSync/issues/373)). A poor recommendation could delay riders for nothing, fail to protect a useful connection, or cause delays downstream. The safeguards are:
- Every decision is written to an audit with the numbers behind it, so a planner can check it by hand ([`simulator/control/decision_audit.py`](https://github.com/team-exception-handlers/TransitSync/blob/main/simulator/control/decision_audit.py))
- The licence agreement on [User Consent and License Agreement](User-Consent-and-License-Agreement) states that results are research outputs, which qualified transit professionals must validate before any real decision
- Planned: a warning in the app that the hold limits are illustrative, not safety-calibrated ([#367](https://github.com/team-exception-handlers/TransitSync/issues/367)). The stakeholder pointed out that a 300 s metro hold is unrealistic ([#366](https://github.com/team-exception-handlers/TransitSync/issues/366))

## Environmental and employment effects

The prototype has no environmental impact beyond normal computing. Holding trains in the real world could change energy use and operating efficiency, but that is outside the scope of the project.

TransitSync is meant to support transit planners and operators, not to replace them. Qualified professionals stay responsible for every real operating decision.

See also the [Risks](Risks) page.

## Course-provided references

- [Stakeholder responsibilities](https://docs.google.com/document/d/1P6A1NbI6TVVKaIzGQbjeRwZRulwWYfhRqqcr-iY8wxg/edit?usp=sharing): includes the liability limitation clause requirement for the software licence
- [IP and copyright ownership guidance](https://docs.google.com/document/d/1TtRzVaiXa2lDG6-i_qAscX5-T10HtB-k2aqd0LR8J7E/edit?usp=sharing)
- [Concordia IP opt-out form](http://www.concordia.ca/content/dam/common/docs/policies/official-policies/VPRGS-9-Annex-A.pdf)
- [University NDA template](https://docs.google.com/document/d/17pe30eOg1tn1yaCTqzb7jvsMKG_G52Tj/edit)
- [MIT license overview](https://en.wikipedia.org/wiki/MIT_License)

AI acknowledgement: drafted with Claude, reviewed and edited by Priyesh
