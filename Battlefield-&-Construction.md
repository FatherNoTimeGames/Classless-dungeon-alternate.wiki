[[Home]] > [[Battlefield & Construction]]

# Battlefield & Construction

## Confirmed Boundary

The board supports movement, interception, and defense of one place. There are no player-placed attacking towers.

## V1 Board and Movement

The board is one broad gridded corridor with lateral movement, not a one-tile-wide track or separately partitioned lanes. Ball x Pit and Plants vs Zombies are layout references; their combat, pacing, physics, and towers are not adopted. Horizontal versus vertical presentation and exact dimensions remain open. Keep movement and exit rules orientation-independent. Four possible approach-direction stage variants could later imply that the objective is surrounded; this is an exploratory presentation/content idea, not four simultaneous lanes or an increase to V1's one-board scope.

V1 uses one authored board and predictable approach paths. The accepted player movement model allows up to two consecutive orthogonal steps per board action, plus a Wait action. The player chooses each step's direction before the world turn resolves; a two-step move can turn. Ordinary movement or waiting advances one world turn; initiation is a zero-time exception, not completed movement. Enemy movement rates may differ.

## Shared Occupancy and Enemy Movement Rates — Confirmed

Keep movement rules as consistent across units as possible. Units cannot occupy the same tile and block one another; enemies do not pass through or stack with other enemies by default.

The specified board-movement profiles are:

| Profile | Board movement rate |
| --- | --- |
| Fast enemy | Two tiles per world turn. |
| Slow enemy | One tile per two world turns. |

These describe board traversal, not the combat Speed value used for action order. Enemy-type assignments, other movement phase/progress and blocked-turn cases remain open; Snare readiness is defined in [[Status Stacking & Control]]. The player has up to two orthogonal steps per board action by default, superseding the earlier one-tile limit.

### Equal-Priority Movement Resolution — Confirmed

Within the same movement-priority group, resolve enemies in spawn order, oldest first. Newly spawned enemies follow existing enemies in that group. This is a board-movement tie-breaker, not combat Speed or a closest-to-objective rule; it does not change priority between groups.

Each enemy checks the board after earlier movement has resolved. If an earlier enemy takes its intended tile, the later enemy chooses another legal movement under its movement rules or waits. A tile vacated earlier in the turn is available; do not predict that a later enemy will vacate its tile. Visual movement can still be presented together.

### Movement Group Order — Confirmed

Resolve board movement in this order: player, fast enemies, regular enemies and Disengagers in one group, slow enemies, then dedicated Hoppers. Within each enemy group use oldest-spawned first. Resolve a fast enemy's two consecutive steps before proceeding to the next enemy; do not interleave steps between enemies. Each step checks current occupancy. Player-initiated and ongoing combat resolves before other enemies move. An enemy-initiated first exchange follows that turn's enemy movement; [[Combat Timing & Actions]] owns the cadence.

### Ordinary Routing — Confirmed Direction

Ordinary enemies prioritize reaching the objective. They do not deliberately avoid the player's surrounding area or reroute solely because a tile is adjacent to the player. Consider the player as a blocker when selecting a step into the player's occupied tile. Forward progress, legal two-step diagonal detours, and sideways routes remain the basis of approach movement; the precise ordering of rerouting around a directly blocking player versus engaging remains to be completed.

### Equally Good Routes — Confirmed

When two legal routes have equal priority, use a fresh 50/50 roll at that movement choice. Check legality and routing priority before rolling. Use the result for that choice; do not reroll the same decision while checking or displaying it. A later equal-choice decision gets a new roll. Enemies do not receive a permanent left/right preference at spawn.

This breaks routing ties between directions, not movement-order ties between enemies; those still use oldest-spawned first. Combat disengagement uses the same roll-at-choice model for equally preferred legal exits, then commits the destination for the exchange; see [[Combat Timing & Actions]].

### Player Step Selection and Engagement — Confirmed

The player may choose a different orthogonal direction for each of the two steps before world-turn resolution. The first step must be legal. If it leaves the player orthogonally adjacent to an enemy, the second step may attempt entry into that enemy's tile to initiate combat. Adjacency alone still does not initiate an encounter.

The attempted occupied-tile entry does not complete: the player remains on the first-step tile and the enemy retains its tile. Initiation itself advances no time and grants no free attack. A player-initiated first exchange resolves in the same world turn before other enemies move, using [[Combat Timing & Actions]] without duplicate world updates. First-step engagement remains possible under the existing occupied-tile rule.

A future dash granted through a tutorial orphanage or player upgrade is an exploratory idea, not a selected ability, acquisition system, or V1 requirement.

### Dedicated Hopper Routing — Confirmed

- Move forward normally when clear.
- If a blocker is directly in the forward path and the opposite landing tile is legal, prefer hopping it over a sideways detour.
- If neither forward movement nor a forward hop is possible, prefer an ordinary sideways walk over a sideways hop.
- If no avoiding route is available, attempt legal engagement before retreating or waiting.
- The player resolves first: player-initiated engagement prevents an ordinary board hop out of that encounter. Adjacency alone does not trigger hopping; the blocker must be in the chosen path.

A dedicated hop can cross a unit, including the player, or an obstruction, with an empty, traversable, in-bounds landing immediately beyond it. It consumes the whole ready movement opportunity. This does not grant a combat disengagement ability. Inclusion of all five roles in V1 remains under roster review.

### Emergency Anti-Boxing Hop — Confirmed

For ordinary non-Hopper enemies, an emergency board hop is available only when no ordinary adjacent movement or legal engagement is available. It is the last movement option before waiting. An open backward tile prevents this hop; an unpreferred direction is not a blocked direction. The landing immediately beyond the blocker must be empty, traversable, and in bounds. If no valid hop exists, wait.

This replaces the earlier restriction to a faster enemy overtaking a slower one. All ordinary movement profiles may use the fallback when ready; their cost is defined below. The dedicated Hopper has the separate proactive exception above.

The future construction system may need a distinct rule when no route to the objective exists despite locally open tiles. That global-route exception is deferred, not implied by this local rule. Board hops do not add combat disengagement options.

### Board-Hop Cost and Readiness — Confirmed

A board hop replaces the enemy's entire available movement opportunity; it is not a universal two-movement-point cost. Emergency anti-boxing hops are available to normal, disengaging, and slow movement profiles as well as fast ones when their eligibility conditions are met. Ordinary enemies use them only as the last movement option before waiting. The dedicated Hopper's intentional hop has the same whole-opportunity cost.

| Movement profile | Hop cost |
| --- | --- |
| Fast | Replaces both normal steps; no additional walking that turn. |
| Regular / Disengager | Replaces the normal one-tile move. |
| Slow | Requires a ready movement opportunity; consumes it, then returns to the normal waiting turn. Cannot hop during its scheduled waiting turn. |
| Dedicated Hopper | Replaces its normal movement for that turn. |

The landing must be empty, traversable, in bounds, and immediately beyond the obstruction. No extra ordinary movement follows the hop. This cost rule does not grant new combat disengagement options or bypass movement-preventing effects.

The remaining direct-blocker routing details and full world-turn sequencing remain open; the hop rules do not complete those systems.

### Multi-Tile Movement and Diagonal Detours

Ordinary two-tile movement resolves as two consecutive orthogonal one-tile steps, checking occupancy at each step. Attempted entry into the player's tile initiates combat rather than silently skipping over the player. Combat disengagement uses its own exit rules; board hopping does not create an escape ability.

Fast enemies prefer a diagonal destination around a slower blocker before considering a hop. Reach that destination through two legal orthogonal steps, costing two movement tiles and requiring a clear intermediate tile. Check occupancy at each step. An empty diagonal destination alone is insufficient if neither intermediate path is legal; this does not grant a direct diagonal step or corner-cutting.

## Snare and Movement Readiness

A world turn has one movement phase; a fast enemy's two steps occur within it. Snare blocks walking, hopping, and disengagement relocation. It stops remaining steps if entered mid-movement. Preserve at most one ready movement opportunity without banking missed movement. A slow enemy's waiting turn overlaps with Snare; a blocked ready move stays ready until legal, then resumes the wait/move cycle. [[Status Stacking & Control]] owns duration, reapplication, examples, and UI terminology.

## Objective Edge and Persistent Attackers

The orphanage spans the destination edge with one shared health pool. Enemies occupy the adjacent playable line to attack it, remaining on the board rather than crossing out of bounds and disappearing. An arrival-turn attack requires one unspent movement opportunity: a fast enemy may attack after its first step reaches adjacency, but not after its second; regular and slow enemies that spend their available move arriving must wait. Once stationed, all profiles may attack once per world turn, independent of movement rate. A player-engagement or disengagement turn prevents an additional objective attack. [[Combat Overview]] owns objective eligibility, testing baselines, and V1 outcomes; [[Combat Timing & Actions]] places attacks after combat and newly applied DoT's first tick.

## Terrain Obstructions — Provisional Default

Default to no authored terrain obstructions on the relatively small battlefield. Keep the playable grid free of placed terrain that blocks movement; this baseline is subject to change, not a permanent exclusion of terrain design.

Board boundaries and remaining movement-conflict cases still need explicit rules; equal-priority enemies use the spawn-order rule above. Units occupy separate tiles and block one another. Nonblocking environmental effects or hazards are not excluded by this decision, but remain optional follow-up scope under [[Prototypes]]. Player construction remains deferred from V1.

## Encounter Contact — Confirmed

- The player attempting to enter an enemy-occupied tile begins an encounter.
- An enemy attempting to enter the player's occupied tile begins an encounter.
- Moving into an empty tile adjacent to an enemy does not begin an encounter.
- An enemy moving into an empty tile adjacent to the player does not begin an encounter.
- Adjacency alone does not start combat. The trigger is the attempted occupied-tile entry, not successful shared occupancy.

Both combatants retain their tiles at entry. Initiation costs no normal board action or world turn and grants no opening advantage. The first combat exchange advances time. Speed determines action order; player-initiated/ongoing exchanges precede other enemy movement, while enemy-initiated first exchanges follow movement under [[Combat Timing & Actions]]. Enemy routing around the player, remaining competing-move cases, and additional arrivals during an existing encounter also need rules. These open cases must not silently weaken the occupied-tile trigger.

## Disengagement Movement

Successful disengagement normally moves the escaping actor to an unoccupied up/down/left/right tile as its action, with no extra ordinary board move in that exchange. Enemy exits prefer sideways, then toward the objective, then toward spawn. The Disengager checks for an available ordinary exit before selecting escape. If no valid exit exists, it continues the encounter and checks again on later exchanges; it does not use an emergency combat-escape hop. Choose the enemy's exit before player ability selection; an equally preferred pair uses a 50/50 roll. Recheck the committed exit at resolution; if it is illegal, stay, spend the action, and start no escape cooldown. [[Combat Timing & Actions]] owns the full rules and five-world-turn cooldown baseline, ready on N+5 after success on N.

These exit preferences do not replace the enemy's ordinary advance toward the objective.

## Escape Availability and Obstruction Persistence

An enemy having no ordinary escape tile should be extremely rare; design toward making it impossible. A blocked Disengager continues combat rather than forcing an escape. Never resolve this by landing on occupied, impassable, or out-of-bounds tiles.

Static board layout alone cannot establish availability under all enemy/player occupancy. Under the no-authored-obstruction baseline, first consider borders, unit crowding, and spawn placement. If blocking terrain or constructions are introduced later, assess chokepoints and obstruction availability/lifetime together. Decide which obstructions persist across turns, encounters, or stages; do not assume permanent blocking. Define and validate an availability rule before claiming an escape guarantee. No reservation, placement restriction, obstruction lifetime, or blocking fallback has yet been selected.

V1 defers player construction and defaults to no authored blocking terrain, so first evaluate board boundaries and unit occupancy. Any later construction system must be checked against the same escape requirement; persistent obstructions must not silently defeat it.

## Proposals Under Exploration

Field constructions could create choke points and environmental effects or hazards. Player construction is deferred from the accepted V1 base scope; a fixed hazard and displacement are optional follow-up tests. Displacement could move enemies into those effects or farther from the objective.

Barricades and persistent hazardous ground are examples, not a committed construction catalog. Hazard behavior and inclusion remain open. Attacking towers are excluded.

## Open Rules

- Board dimensions/orientation, blocked-movement accounting, enemy approach/spawn rules, movement progress, direct-player-blocker routing and remaining competing-move cases.
- If terrain obstructions are reconsidered later, their layouts, generation/authoring method, and escape-availability constraints.
- Construction costs, placement limits, action cost, durability, removal, and repairs.
- Enemy behavior when routes are blocked: attacking obstacles, rerouting, or restricted placement.
- Hazard activation: entry, remaining on a tile, another trigger, or an explicit combination.
- Displacement direction/distance, collision outcomes, encounter termination, and subsequent re-engagement.
- Information needed to judge routes, hazards, and expected arrivals.

Retain this system only if it improves interception and skill decisions enough to justify pathfinding, interface, content, and balance costs. Tower-defense terminology does not imply tower building, multiple bases, autonomous allies, or an extensive construction tree.

See [[Resources]] and [[Status Stacking & Control]].
