[[Home]] > [[Battlefield & Construction]]

# Battlefield & Construction

## Confirmed Boundary

The board supports movement, interception, and defense of one place. There are no player-placed attacking towers.

## V1 Board and Movement

The board is one broad gridded corridor with lateral movement, not a one-tile-wide track or separately partitioned lanes. Ball x Pit and Plants vs Zombies are layout references; their combat, pacing, physics, and towers are not adopted. Horizontal versus vertical presentation and exact dimensions remain open. Keep movement and exit rules orientation-independent. Four possible approach-direction stage variants could later imply that the objective is surrounded; this is an exploratory presentation/content idea, not four simultaneous lanes or an increase to V1's one-board scope.

V1 uses one authored board and predictable approach paths. The accepted player movement model is four-directional movement, one adjacent tile per movement action, and a Wait action. Ordinary movement or waiting advances one world turn; initiation is a zero-time exception, not completed movement. Enemy movement rates may differ.

## Shared Occupancy and Enemy Movement Rates — Confirmed

Keep movement rules as consistent across units as possible. Units cannot occupy the same tile and block one another; enemies do not pass through or stack with other enemies by default.

The specified board-movement profiles are:

| Profile | Board movement rate |
| --- | --- |
| Fast enemy | Two tiles per world turn. |
| Slow enemy | One tile per two world turns. |

These describe board traversal, not the combat Speed value used for action order. Enemy-type assignments, movement phase/progress, and blocked-turn accounting remain open. The player retains the one-tile-per-movement-action baseline.

### Equal-Priority Movement Resolution — Confirmed

Within the same movement-priority group, resolve enemies in spawn order, oldest first. Newly spawned enemies follow existing enemies in that group. This is a board-movement tie-breaker, not combat Speed or a closest-to-objective rule; it does not change priority between groups.

Each enemy checks the board after earlier movement has resolved. If an earlier enemy takes its intended tile, the later enemy chooses another legal movement under its movement rules or waits. A tile vacated earlier in the turn is available; do not predict that a later enemy will vacate its tile. Visual movement can still be presented together.

The full ordering between movement-priority groups and remaining shared-clock phases are separate specifications.

### Ordinary Approach Priority — Confirmed

1. Advance directly toward the objective.
2. Prefer a valid diagonal detour around a blocker, paying its two-step cost.
3. Move sideways to find a route.
4. Use the conditional overtaking hop only when eligible.
5. Otherwise wait.

Respect each unit's available movement allowance; this priority does not grant extra steps. Enemies do not normally choose backward movement toward spawn during approach. Backward disengagement remains separately allowed under its exit priorities.

An empty tile behind the enemy still prevents the ordinary fallback hop, even though the approach behavior does not choose to retreat into it. Hopping is an absolute last resort: do not treat an unpreferred backward step as a blocked tile. If no forward/sideways route exists but the rear is open, the enemy waits instead of hopping.

A dedicated enemy that prioritizes hopping is under consideration as a separate authored exception, not an alteration of these default rules. Its hop cost is agreed below; complete permissions and inclusion in V1 remain under review.

### Conditional Overtaking Hop

The original overtaking case allows a faster enemy to hop over a slower enemy in front of it only when all other movement directions are blocked. The extension to other profiles is recorded under Board-Hop Cost and Readiness below; complete anti-boxing triggers remain to be specified. An available ordinary alternative prevents this hop; it is not normal passing or a general permission to leap units. Units still cannot share a landing tile.

For the specified fast enemy, the hop lands exactly one tile beyond the slower enemy and consumes its full two-tile movement allowance. The landing must be empty, traversable, and within the board; an invalid landing makes the hop unavailable. Handling of blocked movement and whether every unequal-rate pairing qualifies remain open. Keep this ordinary-board-movement exception distinct from the already agreed emergency player-hop during disengagement. The latter is not removed by this decision.

### Board-Hop Cost and Readiness — Confirmed

A board hop replaces the enemy's entire available movement opportunity; it is not a universal two-movement-point cost. Emergency anti-boxing hops are available to normal, disengaging, and slow movement profiles as well as fast ones when their eligibility conditions are met. Ordinary enemies use them only as the last movement option before waiting. The dedicated Hopper's intentional hop has the same whole-opportunity cost.

| Movement profile | Hop cost |
| --- | --- |
| Fast | Replaces both normal steps; no additional walking that turn. |
| Regular / Disengager | Replaces the normal one-tile move. |
| Slow | Requires a ready movement opportunity; consumes it, then returns to the normal waiting turn. Cannot hop during its scheduled waiting turn. |
| Dedicated Hopper | Replaces its normal movement for that turn. |

The landing must be empty, traversable, in bounds, and immediately beyond the obstruction. No extra ordinary movement follows the hop. This cost rule does not grant new combat disengagement options or bypass movement-preventing effects.

The earlier fast-over-slower case retains its full-two-step cost. Broader anti-boxing eligibility, the dedicated Hopper's priorities, and revisions to approach behavior remain separate pending specifications; this agreement settles cost and readiness without completing those rules.

### Multi-Tile Movement and Diagonal Detours

Ordinary two-tile movement resolves as two consecutive orthogonal one-tile steps, checking occupancy at each step. Attempted entry into the player's tile initiates combat rather than silently skipping over the player. The separate disengagement player-hop is unchanged.

Fast enemies prefer a diagonal destination around a slower blocker before considering a hop. Reach that destination through two legal orthogonal steps, costing two movement tiles and requiring a clear intermediate tile. Check occupancy at each step. An empty diagonal destination alone is insufficient if neither intermediate path is legal; this does not grant a direct diagonal step or corner-cutting.

## Terrain Obstructions — Provisional Default

Default to no authored terrain obstructions on the relatively small battlefield. Keep the playable grid free of placed terrain that blocks movement; this baseline is subject to change, not a permanent exclusion of terrain design.

Board boundaries and remaining movement-conflict cases still need explicit rules; equal-priority enemies use the spawn-order rule above. Units occupy separate tiles and block one another. Nonblocking environmental effects or hazards are not excluded by this decision, but remain optional follow-up scope under [[Prototypes]]. Player construction remains deferred from V1.

## Encounter Contact — Confirmed

- The player attempting to enter an enemy-occupied tile begins an encounter.
- An enemy attempting to enter the player's occupied tile begins an encounter.
- Moving into an empty tile adjacent to an enemy does not begin an encounter.
- An enemy moving into an empty tile adjacent to the player does not begin an encounter.
- Adjacency alone does not start combat. The trigger is the attempted occupied-tile entry, not successful shared occupancy.

Both combatants retain their tiles at entry. Initiation costs no normal board action or world turn and grants no opening advantage. The first combat exchange advances time. Speed determines action order; detailed world-turn sequencing remains open in [[Combat Timing & Actions]]. Enemy routing around the player, remaining competing-move cases, and additional arrivals during an existing encounter also need rules. These open cases must not silently weaken the occupied-tile trigger.

## Disengagement Movement

Successful disengagement normally moves the escaping actor to an unoccupied up/down/left/right tile as its action, with no extra ordinary board move in that exchange. Enemy exits prefer sideways, then toward the objective, then toward spawn. Only when no other exit exists and the player blocks the sole route may a V1 enemy hop over the player, landing one tile beyond on an empty, traversable, in-bounds tile. [[Combat Timing & Actions]] owns the complete rules and five-world-turn cooldown baseline.

These exit preferences do not replace the enemy's ordinary advance toward the objective.

## Escape Availability and Obstruction Persistence

An enemy having neither an ordinary escape tile nor a valid fallback hop should be extremely rare; design toward making it impossible. Never resolve this by landing on occupied, impassable, or out-of-bounds tiles.

Static board layout alone cannot establish availability under all enemy/player occupancy. Under the no-authored-obstruction baseline, first consider borders, unit crowding, and spawn placement. If blocking terrain or constructions are introduced later, assess chokepoints and obstruction availability/lifetime together. Decide which obstructions persist across turns, encounters, or stages; do not assume permanent blocking. Define and validate an availability rule before claiming an escape guarantee. No reservation, placement restriction, obstruction lifetime, or blocking fallback has yet been selected.

V1 defers player construction and defaults to no authored blocking terrain, so first evaluate board boundaries and unit occupancy. Any later construction system must be checked against the same escape requirement; persistent obstructions must not silently defeat it.

## Proposals Under Exploration

Field constructions could create choke points and environmental effects or hazards. Player construction is deferred from the accepted V1 base scope; a fixed hazard and displacement are optional follow-up tests. Displacement could move enemies into those effects or farther from the objective.

Barricades and persistent hazardous ground are examples, not a committed construction catalog. Hazard behavior and inclusion remain open. Attacking towers are excluded.

## Open Rules

- Board dimensions/orientation, blocked-movement accounting, enemy approach/spawn rules, movement progress, priority between groups, remaining competing-move cases, and overtaking-hop details.
- If terrain obstructions are reconsidered later, their layouts, generation/authoring method, and escape-availability constraints.
- Construction costs, placement limits, action cost, durability, removal, and repairs.
- Enemy behavior when routes are blocked: attacking obstacles, rerouting, or restricted placement.
- Hazard activation: entry, remaining on a tile, another trigger, or an explicit combination.
- Displacement direction/distance, collision outcomes, encounter termination, and subsequent re-engagement.
- Information needed to judge routes, hazards, and expected arrivals.

Retain this system only if it improves interception and skill decisions enough to justify pathfinding, interface, content, and balance costs. Tower-defense terminology does not imply tower building, multiple bases, autonomous allies, or an extensive construction tree.

See [[Resources]] and [[Status Stacking & Control]].
