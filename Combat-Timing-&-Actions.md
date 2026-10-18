[[Home]] > [[Combat Timing & Actions]]

# Combat Timing & Actions

**Status: Engagement and action-order rules are confirmed. The shared clock remains an accepted, unvalidated V1 testing baseline.**

## V1 Shared Clock Baseline

A complete combat round advances the board by one world turn. V1 player movement allows up to two consecutive orthogonal steps per board action, with each direction chosen before world-turn resolution; a movement or Wait action advances one world turn. Enemy board-movement profiles include two tiles per turn and one tile per two turns; movement progress and phases remain open in [[Battlefield & Construction]]. Attempting occupied-tile entry initiates combat without spending a board action or advancing time; unrelated blocked moves remain open. Thinking and navigating menus do not advance time. Harvesting and construction are deferred from V1; their future time costs remain open.

The purpose is to make time spent fighting matter to the defense. Delaying or damaging an enemy and leaving it unfinished can then be useful while other threats approach.

After initiation, the player selects a combat ability. A combat exchange normally contains one action from each combatant, then advances the next world turn. Higher Speed acts first, with ties favoring the player; initiation itself grants no combat advantage. Direct-damage deaths resolve immediately; a defeated combatant does not take a pending action. Other interruption/cancellation rules remain open. Player-initiated and ongoing exchanges resolve before other enemies move. Enemy-initiated first exchanges follow that turn's enemy movement. Established DoT ticks at turn start, with combat-applied DoT's first tick immediately after its application exchange, before any subsequent enemy movement. Objective attacks resolve after combat and combat-applied DoT's first tick, before spawning. Escape cooldown readiness is defined by turn number below; other cooldown conventions and effects beyond the defined DoT/Snare expiration rules remain open.

## Shared Turn Cadence — Confirmed

Both initiators get a first exchange in the same world turn; this does not require enemy movement to precede every exchange.

- **Player-initiated or ongoing combat:** Resolve beginning-of-turn DoT, then any player approach/initiation, ability selection, and the combat exchange in Speed order. Newly applied DoT instances then deal their first tick and their icon counters decrease; other enemies then take their board movement. The engaged enemy does not gain an ordinary movement action afterward, including if the encounter ends through disengagement.
- **Enemy-initiated combat:** After beginning-of-turn DoT and player movement/Wait, resolve enemy movement. An attempted occupied-tile entry establishes the encounter and retains both actors' current tiles. Finish that enemy movement phase, then resolve the first exchange and newly applied DoT's first tick in the same world turn, even though the player already moved. Do not replay movement or postpone the exchange to the next turn.
- **No encounter:** Resolve the player action, then enemy movement, then the turn-end work.

At turn end, resolve eligible objective attacks, then spawning. Newly combat-applied DoT instances have already received their first tick immediately after the exchange and do not tick again at turn end. Established instances tick only at later turn beginnings. Newly spawned enemies are visible but do not move until the following turn. Apply immediate deaths and the victory/defeat rules in [[Combat Overview]].

An arriving enemy needs an unspent movement opportunity to attack the objective. Enemies engaged with the player at any point in the turn, including disengagement turns, cannot also attack it. Existing engaged actors do not take ordinary board movement; initial approach before a new encounter is allowed. Player second-step initiation retains the player on the intermediate tile and resolves before other enemies move.

The earlier blanket statement that all board movement finishes before combat was introduced in `92f718b` by applying the enemy-initiated description to both cases. The developer clarified that player-initiated combat resolves before enemy movement; that blanket statement is superseded.

Multiple encounter attempts or re-engagement during subsequent enemy movement, other cooldown conventions, control restrictions, and terminal-event edge cases remain open. The initial DoT tick is now explicitly post-exchange; this supersedes the earlier world-turn-end placement.

## Progression Choice Timing — Confirmed

Award practice from resolved qualifying events, then present earned level-two choices after the world turn finishes. Pause for selection; the unlock becomes available next turn. Do not interrupt an exchange or enemy movement, and do not advance time while selecting. [[Skills & Proficiencies]] owns practice eligibility and unlocks.

## Direct Damage and Death — Confirmed

Resolve direct-damage deaths immediately. If the first combatant kills the second, the defeated combatant does not act. Exact simultaneous-death and reaction-chain handling remains open. DoT uses the separate schedule in [[Status Stacking & Control]].

## Consistency Requirements

- An enemy already engaged at turn start receives its combat action without ordinary board movement. A newly initiating enemy may approach and take part in the first exchange that turn; do not repeat its movement.
- Status durations and periodic effects must not receive duplicate updates from board/combat modes. A combat-applied DoT's initial post-exchange tick and next-turn-start tick are intentional separate scheduled events.
- Opening or closing the encounter interface must not accidentally grant or consume an extra turn.
- State which actors advance and resolve simultaneous deaths, arrivals, and objective attacks in a predictable order.

These requirements preserve the shared clock; remaining phase details are identified above.

## Engagement Transition — Confirmed

- Either side attempting to enter the other's occupied tile initiates combat; adjacency alone does not.
- Initiation spends no normal board action, advances no world turn, and grants no free opening attack or priority advantage.
- Both combatants retain their existing board tiles. The attempted entry does not complete as movement.
- Combat controls become available, the player chooses an ability, and the ensuing exchange advances the world turn.
- Other actors use the same world-turn clock. Initiation must not create a separate movement/update step for other enemies.

If an enemy initiates during board advancement, finish the movement phase and resolve the first exchange in that same world turn, even if the player already moved. Preserve resolved movement and do not advance an extra turn. The player can also take a legal first step, then initiate on the second step while remaining on the intermediate tile. Player-initiated and ongoing exchanges resolve before other enemies move; enemy-initiated first exchanges follow movement as described above.

## Action Order — Confirmed

- Higher Speed acts first in the exchange.
- Equal Speed resolves player-first.
- Each combatant normally has one action per exchange. Speed determines order, not extra actions or action frequency.
- Show the expected order before the player commits to the ability.
- Initiation does not determine priority. Choosing an ability first does not necessarily mean executing it first.

This rule leaves room for faster and reactive/slower builds. Exact Speed values, when to sample changing Speed, cancellation rules beyond successful disengagement, and any future priority exceptions still need authoring. Combat Speed does not automatically set board movement rate.

Disengagement destinations must respect occupancy. Ending an encounter while adjacent must not restart it solely because of proximity; an immediate enemy movement attempt into the player's tile remains a separate sequencing case to resolve.

## Disengagement — Confirmed Rules

Player disengagement is in V1 scope. It is a core command available from run start, independent of skill level or passive/active choices. Specific enemy types can attempt and choose disengagement; this is not universal behavior. The original fast-plus-disengagement test pairing is under review against a separate Disengager role; [[Prototypes]] tracks that roster decision.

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

No ordinary board movement occurs between committing escape intent and resolving the exchange, so an exit ordinarily stays legal during it. Later board movement occurs after a player-initiated or ongoing exchange. Revalidation is a safeguard for later effects such as displacement or other changes to occupancy/legality; it does not authorize adding those effects to V1.

## Pending Actions After Successful Disengagement — Confirmed

If the faster combatant successfully disengages before the slower combatant acts:

- Cancel a pending action that requires the departed opponent as its target.
- Allow a self-directed action, such as protection or healing, to resolve if it remains valid under normal action rules.

This applies whether the player or enemy disengages. A canceled opponent-dependent ability consumes the actor's action for that exchange, but spends no resource cost and starts no ability cooldown. Valid self-actions resolve under their normal costs. The exchange still advances the world turn; this does not bypass ordinary action restrictions.

## Enemy Disengagement Intent — Confirmed Requirement

Make an enemy's planned disengagement unmistakable before the player commits an ability. Communicate its place in Speed order and the consequence that a successful faster escape cancels opponent-dependent actions while valid self-directed actions still resolve. This is a specific readability requirement, not a commitment to preview every enemy ability.

Choose and commit the enemy's escape intent and destination before the player selects an ability for that exchange. This does not require other enemies to move first. Keep that choice for the exchange. Show the destination, action order, and whether a successful escape will cancel the player's opponent-targeted action. Revalidation can cause the committed escape to fail; it does not trigger hidden replanning.

## First-Exchange Escape — Comparison Test

Test both allowing enemy disengagement on the first exchange of an encounter and locking it until after that exchange. Neither policy is selected. Compare clear counterplay, wasted player actions, escape frequency, objective pressure, and repeated re-engagement. Define whether the lock resets per encounter and how it interacts with the five-turn cooldown before drawing conclusions.

## Validation

Use a short paper encounter with a durable enemy and a faster approaching threat. Compare finishing the first fight against delaying it and disengaging. Check whether board progression is readable and creates useful choices rather than unavoidable losses.
