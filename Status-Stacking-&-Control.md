[[Home]] > [[Status Stacking & Control]]

# Status Stacking & Control

**Status: Snare behavior, movement readiness, and independent DoT instances/timing are confirmed. The skill/effect roster, numerical values, and remaining status rules are open.**

## Cross-Mode Purpose

Bleeding or slowing an enemy, then leaving it to address another threat, is a proposed part of the defense loop. Its value depends on [[Combat Timing & Actions]].

Ongoing damage could finish an enemy while the player acts elsewhere. Slow could delay an enemy's arrival. Protection, resource storage, and displacement could connect different skills and field effects.

## Damage-over-Time Timing — Confirmed

- A DoT applied in combat deals its first tick immediately after that combat exchange, before any subsequent enemy movement. Show the damage and decrement that instance's icon together so the initial countdown change is clear.
- On every following world turn, it ticks at the beginning until it expires or is removed. It does not also tick at the end of those later turns merely because it remains active.
- Apply scheduled beginning-of-turn damage and remove enemies it kills before they can move or damage the objective. This applies outside encounters as well as during them.
- A combat application on turn N therefore ticks immediately after the application exchange on N and again at the beginning of N+1, if still active. The initial post-exchange tick and next-turn-start tick are intentional; do not add another board/combat-mode tick.

This prevents an enemy killed by its scheduled DoT tick from first damaging the objective that turn. Source credit and effects first applied outside combat remain open. No damage values or tick counts have been chosen.

Direct damage resolves death immediately; a defeated combatant loses its pending action. [[Combat Timing & Actions]] owns the turn cadence and combat order.

## DoT Duration and Independent Instances — Confirmed

Count each DoT instance's remaining damage ticks. A three-tick instance applied in combat on turn N ticks immediately after the application exchange on N, at the beginning of N+1, and at the beginning of N+2, then expires after its final tick. This is an example of the counting rule, not a selected three-tick balance value.

Reapplication adds a separate instance of the same effect with its own remaining duration. Instances contribute their scheduled damage independently; adding one does not refresh the others or merge them into one shared intensity/duration pool. This independent-duration model is the current testing approach. Instance limits, damage values, source attribution, and removal targeting remain open; do not infer an unlimited-stack rule.

### Per-Instance DoT Icons — Confirmed

Each active DoT instance has its own debuff icon, including repeated applications of the same effect. Its number is that instance's remaining damage ticks, not intensity or a combined stack count. A new instance appears next to existing instances without resetting their counters. When an instance deals its scheduled tick, reduce its displayed count by one; remove it after its final tick.

Example with two five-tick Bleeds (illustrative duration, not a selected balance value):

| Event | First Bleed | Second Bleed |
| --- | --- | --- |
| Apply first instance during combat on N | 5 | — |
| Immediately after the application exchange: first instance ticks | 4 | — |
| Start of N+1: first instance ticks | 3 | — |
| Apply second instance during combat on N+1 | 3 | 5 |
| Immediately after the N+1 exchange: only the new instance ticks | 3 | 4 |
| Start of N+2: both instances tick | 2 | 3 |

An existing instance does not gain an extra post-exchange tick when another is applied. A new instance does not tick again at world-turn end; only its initial post-exchange tick and subsequent turn-start ticks apply. This table specifies counters and scheduled DoT events; board/combat movement order remains owned by [[Combat Timing & Actions]]. Overflow layout and inspection details remain open, but separate instance icons and remaining-tick counters are confirmed.

## Snare — Confirmed

Snare prevents ordinary walking, hopping, and disengagement relocation. It does not prevent stationary combat abilities or an objective attack by an enemy already adjacent. Clearly mark relocation-dependent abilities unavailable while snared. It is a movement restriction, not a stun.

There is one board movement phase per world turn. Fast enemies can take two steps within it; neither step is a separate phase or turn. The UI calls Snare duration **turns**; movement-phase wording is only used here to specify exact timing.

- A one-turn Snare applied during combat remains through the next movement phase and expires after that phase.
- Entering a snaring tile during movement stops remaining steps immediately, then holds the unit through the following movement phase before expiring. A fast enemy entering on step one loses step two; that does not count as another turn.
- Reapplying Snare keeps the longer of its current remaining duration or the new application's duration. Do not add durations together or shorten an existing Snare.

These timing rules do not add snaring terrain to V1; field hazards remain optional follow-up scope in [[Prototypes]]. Numerical durations remain to be selected for specific effects.

## Blocked Movement Readiness — Confirmed

Movement-blocking effects preserve at most one ready movement opportunity; missed movement never accumulates into later bursts. Fast enemies do not bank missed steps.

A slow enemy normally waits, moves, waits, moves. Its waiting turn can overlap with Snare. If Snare prevents a ready move, keep that opportunity ready until movement is legal, then return to the normal waiting turn after the move.

Examples:

- Snared on a scheduled waiting turn: it still waits; the restriction and waiting turn overlap.
- Snared on a scheduled moving turn: it retains one ready opportunity and moves at its next legal movement phase.
- Enters a one-turn snare on a moving turn: its next waiting turn overlaps with the snare, and it can move on the following turn.

Queued readiness is not a reservation of a destination; current occupancy and legal movement rules still apply.

## Required Decisions

- Define source attribution, instance limits/removal, other effects' timing, and the remaining UI choices. Preserve the confirmed DoT and Snare rules above.
- State whether and how each effect operates outside encounters. Slow needs explicit board-movement and combat meanings; do not infer both from its name.
- Decide what persists through disengagement, enemy death, encounter transitions, and run boundaries.
- Define how out-of-combat DoT kills affect rewards and skill practice; their timing follows the confirmed schedule.
- Specify trigger frequency, stacking limits, and generated-resource limits before allowing reaction chains.

No numerical status definitions, damage-resolution formula, or control-priority rules are settled.

## Displacement Boundary

A displacement effect in encounter combat needs an explicit board result. Preserve meaningful board location even if the encounter has a separate presentation. Occupied destinations, blocked tiles, hazards, other enemies, and objective boundaries remain open in [[Battlefield & Construction]].
