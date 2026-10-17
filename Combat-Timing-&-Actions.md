[[Home]] > [[Combat Timing & Actions]]

# Combat Timing & Actions

**Status: Accepted V1 testing baseline. The model is unvalidated and is not a finalized rule for the released game.**

## V1 Shared Clock Baseline

A complete combat round advances the board by one world turn. V1 four-directional movement covers one adjacent tile per action; a movement or Wait action advances one world turn. Costs/outcomes for blocked or encounter-triggering movement attempts remain open. Thinking and navigating menus do not advance time. Harvesting and construction are deferred from V1; their future time costs remain open.

The purpose is to make time spent fighting matter to the defense. Delaying or damaging an enemy and leaving it unfinished can then be useful while other threats approach.

The proposed round contains both the player's action and the engaged enemy's response. Exact ordering remains open, including multiple-enemy encounters, extra actions, speed effects, and enemies reaching the objective during combat.

## Consistency Requirements for the Proposal

- An engaged enemy must not receive both its combat action and an extra ordinary board action for the same time step.
- Status duration and periodic effects must not tick twice because an actor appears in both modes.
- Opening or closing the encounter interface must not accidentally grant or consume an extra turn.
- State which actors advance and resolve simultaneous deaths, arrivals, and objective attacks in a predictable order.

These requirements constrain a shared-clock design; they do not settle its detailed sequencing.

## Engagement Transition — Open Timing

An occupied-tile entry attempt triggers combat; becoming adjacent does not. Define whether that attempted step consumes a world turn or is incorporated into the first combat round, how the remaining board updates are handled, and where both actors remain. Neither initiating side has an agreed free opening attack.

Disengagement destinations must respect occupancy. Ending an encounter while adjacent must not restart it solely because of proximity; an immediate enemy movement attempt into the player's tile remains a separate sequencing case to resolve.

## Disengagement Proposal

Feint-like abilities could end an encounter so the player can intercept another threat while the former opponent remains wounded, bleeding, or slowed.

Define the action/time cost, enemy response, destination, re-engagement conditions, and whether the enemy resumes advancing immediately. Prevent repeated engagement/disengagement from creating free attacks or other free actions. No specific Feint ability is authored.

## Validation

Use a short paper encounter with a durable enemy and a faster approaching threat. Compare finishing the first fight against delaying it and disengaging. Check whether board progression is readable and creates useful choices rather than unavoidable losses.
