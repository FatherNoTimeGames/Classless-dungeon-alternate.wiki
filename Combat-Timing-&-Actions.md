[[Home]] > [[Combat Timing & Actions]]

# Combat Timing & Actions

**Status: Engagement and action-order rules are confirmed. The shared clock remains an accepted, unvalidated V1 testing baseline.**

## V1 Shared Clock Baseline

A complete combat round advances the board by one world turn. V1 four-directional movement covers one adjacent tile per action; a movement or Wait action advances one world turn. Attempting occupied-tile entry initiates combat without spending a board action or advancing time; unrelated blocked moves remain open. Thinking and navigating menus do not advance time. Harvesting and construction are deferred from V1; their future time costs remain open.

The purpose is to make time spent fighting matter to the defense. Delaying or damaging an enemy and leaving it unfinished can then be useful while other threats approach.

After initiation, the player selects a combat ability. A combat exchange normally contains one action from each combatant, then advances the next world turn. Higher Speed acts first, with ties favoring the player; initiation itself grants no combat advantage. Death, interruption, and cancellation rules beyond successful disengagement remain to be authored. Exact ordering of board movement, periodic effects, and objective attacks within the world turn is also open.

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

## Action Order — Confirmed

- Higher Speed acts first in the exchange.
- Equal Speed resolves player-first.
- Each combatant normally has one action per exchange. Speed determines order, not extra actions or action frequency.
- Show the expected order before the player commits to the ability.
- Initiation does not determine priority. Choosing an ability first does not necessarily mean executing it first.

This rule leaves room for faster and reactive/slower builds. Exact Speed values, when to sample changing Speed, cancellation rules beyond successful disengagement, and any future priority exceptions still need authoring. Combat Speed does not automatically set board movement rate.

Disengagement destinations must respect occupancy. Ending an encounter while adjacent must not restart it solely because of proximity; an immediate enemy movement attempt into the player's tile remains a separate sequencing case to resolve.

## Disengagement — Capability and Open Rules

Player disengagement is in V1 scope. Specific enemy types must also be capable of attempting disengagement and choosing to do so; this is not a universal behavior for every enemy. V1 uses the existing fast objective-focused enemy as the escape test case: it can try to disengage to resume advancing toward the objective. Its decision conditions and detailed escape ability remain open; no additional enemy archetype is required.

Feint-like abilities could let the player address another threat while leaving an enemy wounded or affected. Enemy disengagement likewise needs defined action timing, success conditions, positions, and subsequent board behavior; the capability does not imply guaranteed escape.

Define the action/time cost, enemy response, destination, re-engagement conditions, and whether the enemy resumes advancing immediately. Prevent repeated engagement/disengagement from creating free attacks or other free actions. No specific player Feint or enemy escape ability is authored. Resource charging/refunds for canceled actions remain open.

## Pending Actions After Successful Disengagement — Confirmed

If the faster combatant successfully disengages before the slower combatant acts:

- Cancel a pending action that requires the departed opponent as its target.
- Allow a self-directed action, such as protection or healing, to resolve if it remains valid under normal action rules.

This applies whether the player or enemy disengages. It does not grant automatic escape success, change Speed order, or bypass other action restrictions. The exchange still advances the world turn under the shared-clock baseline. Costs/refunds for canceled actions remain unspecified.

## Validation

Use a short paper encounter with a durable enemy and a faster approaching threat. Compare finishing the first fight against delaying it and disengaging. Check whether board progression is readable and creates useful choices rather than unavoidable losses.
