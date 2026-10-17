[[Home]] > [[Combat Overview]]

# Combat Overview

## Confirmed Direction

There are two modes:

- **Board movement:** The player travels around the board to choose and reach approaching threats. Enemies are trying to reach and attack the protected place.
- **Encounter combat:** Attempting to enter an enemy-occupied tile, or an enemy attempting to enter the player's tile, begins Final Fantasy-like turn-based combat. Adjacency alone never starts an encounter. The player selects abilities directly; combat is not a sequence of attacks selected on the movement grid.

The defense premise is protecting one place, not building attacking towers. The objective's identity, durability, damage rules, and loss condition remain open.

## Proposed Decision Loop

Read approaching threats, choose an interception, use a developing skill combination, then decide whether to finish the enemy or disengage to address another threat. Between engagements, movement and possible field preparation compete for time.

V1 tests one combat round per board turn and includes disengagement; detailed sequencing, costs, and exit rules remain open in [[Combat Timing & Actions]]. These prototype baselines do not finalize the released game's timing rules.

## Unresolved Encounter Rules

V1 starts with one opponent per encounter. Define turn order, targeting, ability costs, enemy responses, victory rewards, player defeat, and additional arrivals. Choose board positions at entry/exit and their relationship to the battle presentation. Adjacency does not add an enemy to combat by itself.

The defended objective should create understandable priorities. Exact spawn information, enemy intention previews, and other UI remain design work.

See [[Skills & Proficiencies]], [[Status Stacking & Control]], and [[Battlefield & Construction]].
