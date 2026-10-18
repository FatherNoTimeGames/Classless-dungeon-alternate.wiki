[[Home]] > [[Status Stacking & Control]]

# Status Stacking & Control

**Status: DoT tick timing and immediate direct-damage deaths are confirmed. The effect roster, values, and remaining status rules are open.**

## Cross-Mode Purpose

Bleeding or slowing an enemy, then leaving it to address another threat, is a proposed part of the defense loop. Its value depends on [[Combat Timing & Actions]].

Ongoing damage could finish an enemy while the player acts elsewhere. Slow could delay an enemy's arrival. Protection, resource storage, and displacement could connect different skills and field effects.

## Damage-over-Time Timing — Confirmed

- A DoT applied in combat deals its first tick at the end of the world turn in which it was applied.
- On every following world turn, it ticks at the beginning until it expires or is removed. It does not also tick at the end of those later turns merely because it remains active.
- Apply scheduled beginning-of-turn damage and remove enemies it kills before they can move or damage the objective. This applies outside encounters as well as during them.
- A combat application on turn N therefore ticks at the end of N and again at the beginning of N+1, if still active. These adjacent boundary ticks are intentional; do not add another board/combat-mode tick.

This prevents an enemy killed by its scheduled DoT tick from first damaging the objective that turn. Duration counting, expiration relative to the final tick, stacking/reapplication, source credit, and effects first applied outside combat remain open. No damage values or tick counts have been chosen.

Direct damage resolves death immediately; a defeated combatant loses its pending action. [[Combat Timing & Actions]] owns the turn cadence and combat order.

## Required Decisions

- Define duration units, expiration boundaries, stacking, reapplication, source attribution, and non-DoT timing. Preserve the confirmed DoT schedule above.
- State whether and how each effect operates outside encounters. Slow needs explicit board-movement and combat meanings; do not infer both from its name.
- Decide what persists through disengagement, enemy death, encounter transitions, and run boundaries.
- Define how out-of-combat DoT kills affect rewards and skill practice; their timing follows the confirmed schedule.
- Specify trigger frequency, stacking limits, and generated-resource limits before allowing reaction chains.

No numerical status definitions, damage-resolution formula, or control-priority rules are settled.

## Displacement Boundary

A displacement effect in encounter combat needs an explicit board result. Preserve meaningful board location even if the encounter has a separate presentation. Occupied destinations, blocked tiles, hazards, other enemies, and objective boundaries remain open in [[Battlefield & Construction]].
