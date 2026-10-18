[[Home]] > [[Prototypes]]

# V1 Prototype

**Status: Accepted prototype feature scope. Implementation has not been authorized.** Exact mechanics are being specified system by system. Prototype baselines are experiments, not validated final-game rules.

## Purpose

Test one complete defense scenario: navigate to intercept enemies, fight through directly selected abilities, develop skills through use, combine their effects, and protect the objective.

## Accepted Scope

- One player, one small authored board, one defended objective, and enemy entry points. The board is one broad gridded corridor with lateral, four-directional movement. Units occupy separate tiles and block one another; orientation and dimensions remain open in [[Battlefield & Construction]]. Default to no authored terrain obstructions on this small board, subject to later reassessment.
- Player movement allows up to two consecutive orthogonal steps per board action. Choose each direction before the world turn resolves; a legal first step may set up second-step engagement. See [[Battlefield & Construction]].
- Predictable enemy advancement, including fast (two tiles/turn) and slow (one tile/two turns) profiles. Resolve player, fast, regular/Disengager, slow, then Hopper movement; within enemy groups use oldest-spawned first. Resolve both fast steps before the next enemy and check current occupancy at each step. Diagonal detours cost two legal orthogonal steps with a clear intermediate tile. When two legal board routes have equal priority, roll 50/50 at that choice; do not assign a permanent preference at spawn.
- Board hops consume the whole ready movement opportunity. Slow enemies cannot hop on scheduled waiting turns and return to waiting after a hop. Ordinary emergency hops require no ordinary adjacent movement or legal engagement; an open backward tile prevents them. Dedicated Hoppers prefer a forward hop over sideways detours, but sideways walking over sideways hopping. All landings must be immediately beyond the blocker, empty, traversable, and in bounds. [[Battlefield & Construction]] owns the rules; ordinary enemies do not avoid the player's surrounding area; direct-blocker rerouting versus engagement remains to be completed. Movement rates and groups do not set combat Speed.
- One-opponent encounter combat triggered when either side attempts to enter the other's occupied tile. Adjacency alone does not trigger combat. Initiation is free of board-action/time cost; both actors retain their tiles.
- Resolve beginning-of-turn established DoT ticks before movement or objective attacks. Resolve player-initiated and ongoing exchanges before other enemy movement. An enemy-initiated first exchange follows movement but still resolves in the same world turn; the player may already have moved. A combat-applied DoT first ticks immediately after its application exchange, before subsequent enemy movement, updating damage and its icon countdown together; later ticks occur at turn beginnings, with no extra turn-end tick. Direct-damage deaths resolve immediately and cancel the defeated actor's pending action.
- Spawn enemies at turn end, visible immediately but first eligible to move on the following turn. Spawn occupancy handling remains open.
- Test one complete combat round per board turn. Higher Speed acts first, player wins ties, and Speed changes order rather than action count. Show expected order before commitment. Engaged enemies and status effects must not receive duplicate updates across modes; see [[Combat Timing & Actions]].
- Disengagement uses the combat action in Speed order and preserves enemy health/applicable effects. Normally exit to an unoccupied up/down/left/right tile, without an extra ordinary board move. Enemy exit preferences and blocked-exit checks are defined in [[Combat Timing & Actions]]. Test five-world-turn cooldowns for player/enemy escape abilities; a legal ready escape succeeds without a chance roll, with success on N making it ready on N+5. Enemy intent/destination is committed before player ability selection, with 50/50 equal-exit ties. An invalidated exit spends the action but starts no escape cooldown; canceled opponent-targeted actions spend neither resource costs nor cooldowns. Additional escape resource costs, control restrictions, and escape availability remain open.
- Use-based skill progression reaching at least one development milestone during the scenario.
- Systemic interactions shared across skills; at least one interaction must accept effects supplied by more than one skill.
- A small effect set operating consistently across board and encounter combat. Snare blocks movement/hops/escape, preserves one ready movement opportunity, and permits stationary actions. DoT applications are separate instances with independent remaining ticks, each shown by its own icon and countdown; reapplication does not reset older counters. [[Status Stacking & Control]] owns timing and reapplication; the specific skill/effect roster and values remain to be authored.
- Player/objective health and finite enemies. The orphanage occupies the destination edge with shared health. Test persistent adjacent attackers. On arrival, an attack costs one remaining movement opportunity: fast enemies may attack after arriving on their first step, but not their second; regular/slow arrivals spend their move and wait. Once stationed, every profile attacks at most once per world turn. Player engagement prevents an objective attack that turn, including disengagement turns. Use equal per-hit objective damage across prototype roles; numerical values and control-effect restrictions remain open.
- Objective attacks resolve after combat and newly combat-applied DoT's first tick, before spawning. Win after the finite spawn sequence is exhausted and all living enemies are gone; lose immediately at zero player or objective health, with defeat taking precedence over coincident victory. Restart resets the scenario and prototype progression. [[Combat Overview]] owns these rules.
- Controller operation for movement, targeting, menus, progression choices, and restart; readable health, statuses, skill progress, and board-time changes. The preferred encounter UI exposes combat buttons while leaving the board visible.
- Editor controls for configuring supported content and interactions without routine gameplay-code edits.

## Initial Test Content

### Equipment-First Opening — Confirmed Revision

Start with a chosen weapon, defensive option, and prototype accessory choice. The weapon supplies its regular attack, the accessory grants an initial ability, and core disengagement is available from the start without a skill unlock. Equipment drives use-based practice and a level-two choice between one passive and one active. Sickle is the Bleed test weapon without Bleed on its regular attack; shield supplies base defense and offers passive versus active Guard at level 2. Rope belongs in the accessory slot for testing ahead of its intended later full-game unlock; its exact ability and accessory skill/XP association remain open. Shield practice requires actual damage reduction against a hostile attack. Present earned level-two choices after the world turn finishes, paused, for use next turn. [[Skills & Proficiencies]] owns the detail.

The earlier three-skills/three-starting-actions content target below is under revision. It must not grant immediate sickle Bleed or shield Guard contrary to the new opening; an initial accessory ability is explicitly allowed. Reassess test loadouts, ability branches, accessory skill/XP, and progression opportunities before finalizing this fixture. Persistent capped Guard and action-only skill ability costs are agreed in [[Resources]].

### Earlier Content Target — Under Review

Earlier working content targets, now under review: three skills, each with a starting action and one earned development; three enemy types (basic, fast objective threat, durable); and one short scenario with a fixed spawn sequence for comparisons. These are prototype targets, not a release content quota. The specific skill roster and numerical content remain open. The earlier fast-plus-disengagement pairing is under roster review below. Make its escape intent obvious before commitment and compare first-exchange escape allowed versus locked; neither policy is selected.

Prototype progression resets on restart for controlled comparisons. This does not decide final-game persistence.

### Roster Review

[[Art & Enemy Direction]] records the selected visual concepts for these five cases: Late Arrival (normal), Kneeler (fast), Vigil (slow), Other Brother (disengaging), and Wall Child (hopper). This selects an art lineup without settling the revised mechanical test roster or authorizing polished assets for V1.

The developer is considering five movement/behavior test cases: normal, slow, fast, disengaging, and hop-prioritizing. The earlier three-type target and fast-plus-disengagement pairing are under review; the revised roster remains open, while hop cost, local emergency eligibility, and dedicated-Hopper preferences are now agreed. Keep board movement rate, combat Speed, and special behaviors independently authorable so they can be tested separately before combinations are added.

## Ordered Implementation Steps

This is an implementation plan for later authorization. Design each step and its interactions before coding it. Editable fields and controller interaction accompany the system they support, rather than waiting until the last step.

| Step | Deliverable | Dependencies and completion check |
| --- | --- | --- |
| 0. Authoring workflow | Select the engine and confirm a practical Android-tablet editing/testing workflow with a connected controller. Define the first content-editing controls. | No implementation until requested. The developer must be able to operate the chosen workflow. |
| 1. Board and world turns | Lane/grid, player position, movement, wait, and one authoritative world-turn counter. Expose board dimensions and movement settings. | Broad corridor and up to two player-selected orthogonal steps per board action are agreed. Initiation and menus cost no time; ordinary movement/Wait advance one turn. Resolve other blocked moves. |
| 2. Enemy approach and objective | Enemy entry/advance rules, fixed spawn schedule, objective damage, health, victory/defeat, restart. Editable enemy and scenario settings. | Uses Step 1. Enemies approach predictably and the scenario can end correctly without full combat. |
| 3. Encounter combat | Contact/engagement transition, direct ability selection, basic attack, enemy response, health changes, and return to board. Editable basic attacks. | Uses Steps 1–2. Attempted occupied-tile entry retains both entry tiles; resolve player-initiated exchanges before other enemy movement and enemy-initiated exchanges after movement, both within that same turn. Advance the world once without replaying movement. |
| 4. Effects and disengagement | Shared effect state, durations/ticks, and an exit action with a cost and legal destination. Editable effects and exit settings. | Uses Step 3. An enemy can remain wounded/affected after exit. If a faster actor successfully disengages, cancel opponent-dependent actions; valid self-actions still resolve. Test the selected disengagement fixture escaping; prevent duplicate ticks/free re-engagement actions. |
| 5. Skill combinations | Author the selected equipment actions, level-two passive/active alternatives, and supported conditions/effects needed to combine them. Add inspectable reaction feedback and authoring controls. | Uses Step 4. One shared interaction works with multiple suppliers; changing a supported combination requires no code edit. |
| 6. Use-based development | Qualifying practice, visible XP, one milestone per skill, earned active/passive development, and prototype reset. Editable requirements and rewards. | Uses Step 5. Actual use changes options during the scenario. Award practice from resolved qualifying events; present earned choices after turn completion for next-turn use. Define remaining weapon/accessory eligibility first. |
| 7. Complete V1 evaluation | Tune the fixed scenario, all three enemy types and skill developments; verify controller flow, readable state, and developer authoring. | Compare distinct builds against identical threats. Validate interception, leaving enemies unfinished, progression, and independent content editing before expansion. |

Steps describe deliverables; they do not approve unresolved rules in other pages. Record chosen values as testing baselines and use a short paper walkthrough before implementing the shared clock.

## Optional Follow-Up

One fixed hazard and one displacement ability can test additional board/combat interactions after the core loop works. A hazard must remain nonblocking under the current no-terrain-obstruction baseline unless that baseline is explicitly changed. Their detailed rules are not part of the accepted base implementation.

## Deferred from V1

Player construction, harvesting, base meta-upgrades, procedural maps, a large equipment system, polished art, and final persistence. These remain possible game systems; deferral is specific to this prototype. Attacking towers remain excluded from the game.

## Disengagement Comparison and Edge Cases

- Test enemy escape on the first combat exchange versus a first-exchange lock. Track wasted actions, readability, objective pressure, re-engagement, and cooldown interactions.
- Communicate escape intent before player commitment and make faster-escape cancellation consequences clear.
- Test relative exit preferences under horizontal and vertical layouts without committing four stages to V1.
- Confirm a blocked Disengager continues fighting instead of selecting an illegal escape or using a combat-escape hop.
- Under the no-authored-obstruction baseline, stress borders and unit crowding for situations with no valid ordinary exit. Revisit narrow passages if blocking terrain is introduced. The goal is to eliminate these situations; no tested guarantee exists yet.

The overtaking-hop test must also cover a fast enemy behind a slower one: ordinary alternatives available versus all other directions blocked, valid versus occupied landing space, and contact with the player during a multi-tile move. Do not conflate board hops with combat disengagement; the earlier emergency combat-escape hop has been superseded.

## Evaluation Gate

V1 succeeds when leaving an enemy unfinished is sometimes useful, different skill combinations change decisions against the same threats, use-based development changes options during play, board progression is understandable, and the developer can tune/author supported content independently.

At each step, review clarity, enjoyment where playable, effort, and AI usage. A working loop is a reason to evaluate, not automatically to add more systems.
