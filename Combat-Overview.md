[[Home]] > [[Combat Overview]]

# Combat Overview

## Confirmed Direction

There are two interaction states sharing the same board:

- **Board movement:** The player travels around the board to choose and reach approaching threats. Enemies are trying to reach and attack the protected place.
- **Encounter combat:** Attempting to enter an enemy-occupied tile, or an enemy attempting to enter the player's tile, begins Final Fantasy-like turn-based combat. Adjacency alone never starts an encounter. The player selects abilities directly. Initiation costs no board action or world turn; both combatants retain their tiles.

The defense premise is protecting one place, not building attacking towers. The objective's identity, durability, damage rules, and loss condition remain open.

## Preferred Presentation

Show combat buttons or a panel while keeping the board visible, rather than repeatedly switching to a separate battle screen. This preserves awareness of other threats. Exact interface layout is open; action order is independent of the presentation.

## Proposed Decision Loop

Read approaching threats, choose an interception, use a developing skill combination, then decide whether to finish the enemy or disengage to address another threat. Between engagements, movement and possible field preparation compete for time.

V1 tests one combat round per board turn and includes disengagement; detailed sequencing, costs, and exit rules remain open in [[Combat Timing & Actions]]. These prototype baselines do not finalize the released game's timing rules.

## Unresolved Encounter Rules

V1 starts with one opponent per encounter. Define turn order, targeting, ability costs, enemy responses, victory rewards, player defeat, and additional arrivals. Entry positions remain unchanged; exit positions and additional-arrival behavior remain open. Adjacency does not add an enemy to combat by itself.

The defended objective should create understandable priorities. Exact spawn information, enemy intention previews, and other UI remain design work.

See [[Skills & Proficiencies]], [[Status Stacking & Control]], and [[Battlefield & Construction]].
