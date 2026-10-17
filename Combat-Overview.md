[[Home]] > [[Combat Overview]]

# Combat Overview

## Confirmed Direction

There are two interaction states sharing the same board:

- **Board movement:** The player travels around the board to choose and reach approaching threats. Enemies are trying to reach and attack the protected place.
- **Encounter combat:** Attempting to enter an enemy-occupied tile, or an enemy attempting to enter the player's tile, begins Final Fantasy-like turn-based combat. Adjacency alone never starts an encounter. The player selects abilities directly. Initiation costs no board action or world turn; both combatants retain their tiles.

The defense premise is protecting one place, not building attacking towers. The objective's identity, durability, damage rules, and loss condition remain open.

## Preferred Presentation

Show combat buttons or a panel while keeping the board visible, rather than repeatedly switching to a separate battle screen. This preserves awareness of other threats. Exact interface layout is open; action order is independent of the presentation. An enemy planning disengagement must give an unmistakable warning before the player commits, including the action-order/cancellation consequence. Intent commitment and change rules remain open.

## Proposed Decision Loop

Read approaching threats, choose an interception, use a developing skill combination, then decide whether to finish the enemy or disengage to address another threat. Between engagements, movement and possible field preparation compete for time.

V1 tests one combat round per board turn and includes disengagement; detailed sequencing, costs, and exit rules remain open in [[Combat Timing & Actions]]. These prototype baselines do not finalize the released game's timing rules.

## Confirmed Action Order and Enemy Capability

Higher Speed acts first; ties favor the player. Speed changes order rather than action count. The player sees the expected order before committing. See [[Combat Timing & Actions]] for the full rule.

Specific enemy types can attempt and choose to disengage. V1 uses the existing fast objective-focused enemy to test escape and resuming its approach. This does not grant escape behavior to all enemies. Disengagement uses the combat action and normal Speed order, with a five-world-turn cooldown testing baseline. Exit priorities, the exceptional player-hop, and remaining open details are owned by [[Combat Timing & Actions]].

When a faster actor successfully disengages, cancel the slower actor's pending action if it requires the departed opponent. Valid self-directed actions can still resolve. Cost/refund handling remains open in [[Combat Timing & Actions]].

## Unresolved Encounter Rules

V1 starts with one opponent per encounter. Define targeting, ability costs, enemy responses, victory rewards, player defeat, and additional arrivals. Action order and pending-action handling after successful disengagement are confirmed; other cancellation and disengagement details remain open. Entry positions remain unchanged; ordinary escape exits are adjacent and unoccupied. Fallback hops land one tile beyond the player only on an empty, traversable, in-bounds tile; handling layouts/occupancy without any valid escape and additional-arrival behavior remain open. Adjacency does not add an enemy to combat by itself.

The defended objective should create understandable priorities. Exact spawn information, previews beyond the required disengagement warning, and detailed UI layout remain design work.

See [[Skills & Proficiencies]], [[Status Stacking & Control]], and [[Battlefield & Construction]].
