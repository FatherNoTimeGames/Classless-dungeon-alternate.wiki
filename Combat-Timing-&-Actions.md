[[Home]] > [[Combat Timing & Actions]]

# Combat Timing & Actions

**Status: Engagement and action-order rules are confirmed. The shared clock remains an accepted, unvalidated V1 testing baseline.**

## V1 Shared Clock Baseline

A complete combat round advances the board by one world turn. V1 player movement allows up to two consecutive orthogonal steps per board action, with each direction chosen before world-turn resolution; a movement or Wait action advances one world turn. Enemy board-movement profiles include two tiles per turn and one tile per two turns; movement progress and phases remain open in [[Battlefield & Construction]]. Attempting occupied-tile entry initiates combat without spending a board action or advancing time; unrelated blocked moves remain open. Thinking and navigating menus do not advance time. Harvesting and construction are deferred from V1; their future time costs remain open.

The purpose is to make time spent fighting matter to the defense. Delaying or damaging an enemy and leaving it unfinished can then be useful while other threats approach.

After initiation, the player selects a combat ability. A combat exchange normally contains one action from each combatant, then advances the next world turn. Higher Speed acts first, with ties favoring the player; initiation itself grants no combat advantage. Direct-damage deaths resolve immediately; a defeated combatant does not take a pending action. Other interruption/cancellation rules remain open. The confirmed cadence below places board movement before combat, established DoT ticks at turn start, and combat-applied DoT's first tick at turn end. Objective attacks resolve after combat and combat-applied DoT's first tick, before spawning. Escape cooldown readiness is defined by turn number below; other cooldown conventions and effects beyond the defined DoT/Snare expiration rules remain open.

## Shared Turn Cadence — Confirmed

The same turn cadence applies regardless of who initiates combat:

1. At the beginning of the world turn, resolve scheduled damage-over-time ticks and remove enemies they kill before movement or objective attacks.
2. Resolve board movement using the agreed player/enemy priority and occupancy rules. Present movement together; finish the movement phase before resolving combat. An attempted opposing occupied-tile entry establishes an encounter and retains both actors' current tiles.
3. If an encounter is active, the player chooses an ability and the combatants resolve one exchange in Speed order. A newly initiated encounter gets its first exchange this turn, including when the player already moved before an enemy initiated. Do not postpone it because of the initiating enemy's position in movement order.
4. At turn end, resolve the first tick of DoT applied in that turn's combat, then eligible surviving enemies attack the objective at most once each. Arrival requires an unspent movement opportunity; enemies engaged with the player at any point that turn, including disengagement turns, cannot also attack the orphanage. Spawn new enemies afterward; they become visible but do not move until the following turn. Resolve death immediately and apply the defeat/victory rules in [[Combat Overview]].
5. Begin the next world turn without replaying movement or the combat exchange.

This replaces any assumption that the player must choose exclusively between approaching and participating in a newly initiated exchange. Player-initiated engagement on the second step also gets its first exchange in that same world turn. It does not grant an opening attack outside the exchange or change Speed order.

Units already in combat do not take ordinary board movement. Initial approach movement before an encounter is established is allowed; do not repeat it after the exchange. Multiple encounter attempts in one movement phase, control-effect restrictions on objective attacks, other cooldown conventions, other effects' expiration, and terminal-event edge cases remain open. The turn is not fully specified until those details are resolved.

## Direct Damage and Death — Confirmed

Resolve direct-damage deaths immediately. If the first combatant kills the second, the defeated combatant does not act. Exact simultaneous-death and reaction-chain handling remains open. DoT uses the separate schedule in [[Status Stacking & Control]].

## Consistency Requirements

- An enemy already engaged at turn start receives its combat action without ordinary board movement. A newly initiating enemy may approach and take part in the first exchange that turn; do not repeat its movement.
- Status durations and periodic effects must not receive duplicate updates from board/combat modes. A combat-applied DoT's turn-end first tick and next-turn-start tick are intentional separate scheduled events.
- Opening or closing the encounter interface must not accidentally grant or consume an extra turn.
- State which actors advance and resolve simultaneous deaths, arrivals, and objective attacks in a predictable order.

These requirements preserve the shared clock; remaining phase details are identified above.

## Engagement Transition — Confirmed

- Either side attempting to enter the other's occupied tile initiates combat; adjacency alone does not.
- Initiation spends no normal board action, advances no world turn, and grants no free opening attack or priority advantage.
- Both combatants retain their existing board tiles. The attempted entry does not complete as movement.
- Combat controls become available, the player chooses an ability, and the ensuing exchange advances the world turn.
- Other actors use the same world-turn clock. Initiation must not create a separate movement/update step for other enemies.

If an enemy initiates during board advancement, finish the movement phase and resolve the first exchange in that same world turn, even if the player already moved. Preserve resolved movement and do not advance an extra turn. The player can also take a legal first step, then initiate on the second step while remaining on the intermediate tile. Both cases use the shared cadence above.

## Action Order — Confirmed

- Higher Speed acts first in the exchange.
- Equal Speed resolves player-first.
- Each combatant normally has one action per exchange. Speed determines order, not extra actions or action frequency.
- Show the expected order before the player commits to the ability.
- Initiation does not determine priority. Choosing an ability first does not necessarily mean executing it first.

This rule leaves room for faster and reactive/slower builds. Exact Speed values, when to sample changing Speed, cancellation rules beyond successful disengagement, and any future priority exceptions still need authoring. Combat Speed does not automatically set board movement rate.

Disengagement destinations must respect occupancy. Ending an encounter while adjacent must not restart it solely because of proximity; an immediate enemy movement attempt into the player's tile remains a separate sequencing case to resolve.

## Disengagement — Confirmed Rules

Player disengagement is in V1 scope. Specific enemy types can attempt and choose disengagement; this is not universal behavior. The original fast-plus-disengagement test pairing is under review against a separate Disengager role; [[Prototypes]] tracks that roster decision.

- Disengagement uses the actor's combat action and resolves in the normal Speed order.
- A ready disengagement ability succeeds if its destination is legal when it resolves, subject to normal action restrictions; there is no escape-chance roll. Successful disengagement ends the encounter and relocates the escaping actor. The other actor keeps its tile.
- Normally relocate one tile up, down, left, or right to an unoccupied destination; no diagonal step. The player chooses their exit. Enemies use the preference below.
- Relocation replaces the escaping actor's ordinary board movement for that exchange; it does not grant an extra movement update.
- Adjacency after exit does not automatically restart combat.
- Player and enemy disengagement abilities have a **five-world-turn cooldown as an initial testing baseline**, tunable. Start it on successful escape on turn N; the ability is ready again on turn N+5. For example, use on turn 4, reuse on turn 9. Encounter transitions do not reset it; menus advance no time.

Snare prevents disengagement relocation, and relocation-dependent abilities are unavailable while it is active. Additional escape resource costs and other control-effect restrictions remain open. A failed escape's resource handling is not decided by the canceled-opponent-action rule below.

### Enemy Exit Preference — Confirmed

Use directions relative to the objective, independent of horizontal or vertical presentation:

1. Prefer an available sideways exit, perpendicular to the approach toward the objective.
2. If neither sideways exit is available, prefer a forward exit toward the objective.
3. Otherwise use a backward exit toward spawn.

When two exits have equal preference and are legal, roll 50/50 once at that choice, then commit to the selected exit for the exchange. The Disengager requires an available ordinary exit before selecting its escape ability. These priorities apply to disengagement, not ordinary approach movement.

### Blocked Enemy Escape — Confirmed Revision

The Disengager checks for a legal ordinary relocation before selecting disengagement. If blocked on every side except the player's direction, it continues fighting and checks again each exchange. It does not hop over the player to escape combat. This supersedes the earlier emergency combat-escape hop.

Ordinary emergency board hops and the dedicated Hopper's intentional movement are separate rules in [[Battlefield & Construction]]. They do not end an encounter or grant disengagement.

Aim to make fully blocked exits extremely rare through field and occupancy design. No escape-availability guarantee has been validated.

### Exit Revalidation and Failed Escape — Confirmed

Recheck the committed destination when the ability resolves. If it has become illegal, the actor stays in place, spends its combat action, and receives no escape cooldown. Do not silently choose another exit. Resource costs/refunds for this failed escape remain open until combat resources are defined.

Under current rules, board movement finishes before escape intent is committed, so an exit ordinarily stays legal throughout the exchange. Revalidation is a safeguard for later effects such as displacement or other changes to occupancy/legality; it does not authorize adding those effects to V1.

## Pending Actions After Successful Disengagement — Confirmed

If the faster combatant successfully disengages before the slower combatant acts:

- Cancel a pending action that requires the departed opponent as its target.
- Allow a self-directed action, such as protection or healing, to resolve if it remains valid under normal action rules.

This applies whether the player or enemy disengages. A canceled opponent-dependent ability consumes the actor's action for that exchange, but spends no resource cost and starts no ability cooldown. Valid self-actions resolve under their normal costs. The exchange still advances the world turn; this does not bypass ordinary action restrictions.

## Enemy Disengagement Intent — Confirmed Requirement

Make an enemy's planned disengagement unmistakable before the player commits an ability. Communicate its place in Speed order and the consequence that a successful faster escape cancels opponent-dependent actions while valid self-directed actions still resolve. This is a specific readability requirement, not a commitment to preview every enemy ability.

Choose and commit the enemy's escape intent and destination after board movement and before the player selects an ability. Keep that choice for the exchange. Show the destination, action order, and whether a successful escape will cancel the player's opponent-targeted action. Revalidation can cause the committed escape to fail; it does not trigger hidden replanning.

## First-Exchange Escape — Comparison Test

Test both allowing enemy disengagement on the first exchange of an encounter and locking it until after that exchange. Neither policy is selected. Compare clear counterplay, wasted player actions, escape frequency, objective pressure, and repeated re-engagement. Define whether the lock resets per encounter and how it interacts with the five-turn cooldown before drawing conclusions.

## Validation

Use a short paper encounter with a durable enemy and a faster approaching threat. Compare finishing the first fight against delaying it and disengaging. Check whether board progression is readable and creates useful choices rather than unavoidable losses.
