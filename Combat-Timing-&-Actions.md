[[Home]] > [[Combat Timing & Actions]]

# Combat Timing & Actions

**Status: Accepted V1 testing baseline. The model is unvalidated and is not a finalized rule for the released game.**

## V1 Shared Clock Baseline

A complete combat round advances the board by one world turn. V1 four-directional movement covers one adjacent tile per action; a movement or Wait action advances one world turn. Attempting occupied-tile entry initiates combat without spending a board action or advancing time; unrelated blocked moves remain open. Thinking and navigating menus do not advance time. Harvesting and construction are deferred from V1; their future time costs remain open.

The purpose is to make time spent fighting matter to the defense. Delaying or damaging an enemy and leaving it unfinished can then be useful while other threats approach.

After initiation, the player selects a combat ability. A combat exchange normally contains one action from each combatant, then advances the next world turn. Which combatant resolves first remains under discussion; initiation itself grants no combat advantage. Death, interruption, and other action-cancellation rules remain to be authored. Exact ordering of board movement, periodic effects, and objective attacks within the world turn is also open.

## Consistency Requirements for the Proposal

- An engaged enemy must not receive both its combat action and an extra ordinary board action for the same time step.
- Status duration and periodic effects must not tick twice because an actor appears in both modes.
- Opening or closing the encounter interface must not accidentally grant or consume an extra turn.
- State which actors advance and resolve simultaneous deaths, arrivals, and objective attacks in a predictable order.

These requirements constrain a shared-clock design; they do not settle its detailed sequencing.

## Engagement Transition — Confirmed

- Either side attempting to enter the other's occupied tile initiates combat; adjacency alone does not.
- Initiation spends no normal board action, advances no world turn, and grants no free opening attack or priority advantage.
- Both combatants retain their existing board tiles. The attempted entry does not complete as movement.
- Combat controls become available, the player chooses an ability, and the ensuing exchange advances the world turn.
- Other actors use the same world-turn clock. Initiation must not create a separate movement/update step for other enemies.

If an enemy initiates during board advancement, preserve the current turn's state and avoid repeating already-resolved movement when the exchange advances time. The exact phase sequence needs specification.

## Action Order — Open Decision

The developer is considering Speed-based order versus always allowing the player to act first. Speed-based order could support builds benefiting from acting second. No permanent player-first rule, Speed value, tie-breaker, or extra-action system is adopted.

Choosing a combat ability before resolution does not necessarily mean acting first. Define action order independently of who initiated, and distinguish order from action frequency and board movement speed.

Disengagement destinations must respect occupancy. Ending an encounter while adjacent must not restart it solely because of proximity; an immediate enemy movement attempt into the player's tile remains a separate sequencing case to resolve.

## Disengagement Proposal

Feint-like abilities could end an encounter so the player can intercept another threat while the former opponent remains wounded, bleeding, or slowed.

Define the action/time cost, enemy response, destination, re-engagement conditions, and whether the enemy resumes advancing immediately. Prevent repeated engagement/disengagement from creating free attacks or other free actions. No specific Feint ability is authored.

## Validation

Use a short paper encounter with a durable enemy and a faster approaching threat. Compare finishing the first fight against delaying it and disengaging. Check whether board progression is readable and creates useful choices rather than unavoidable losses.
