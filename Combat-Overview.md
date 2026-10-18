[[Home]] > [[Combat Overview]]

# Combat Overview

## Confirmed Direction

There are two interaction states sharing the same board:

- **Board movement:** The player travels around the board to choose and reach approaching threats. Enemies are trying to reach and attack the protected place.
- **Encounter combat:** Attempting to enter an enemy-occupied tile, or an enemy attempting to enter the player's tile, begins Final Fantasy-like turn-based combat. Adjacency alone never starts an encounter. The player selects abilities directly. Initiation costs no board action or world turn; both combatants retain their tiles.

The defense premise is protecting the orphanage, not building attacking towers. It spans the destination edge and has one shared health pool; the objective rules and V1 outcomes are below.

## Objective Defense — Confirmed Direction and Testing Baseline

- The orphanage spans the corridor's destination edge, with one shared health pool. All positions along that edge threaten the same objective; there are no separately modeled doors or rooms to defend.
- Test persistent attackers in V1. Enemies stop on playable tiles orthogonally adjacent to the orphanage and remain on the battlefield, attacking repeatedly until killed. They do not deal damage and disappear as a breach mechanic.
- Objective attacks originate from the adjacent playable line, not from entering the orphanage or leaving the board.
- On an arrival turn, an objective attack costs one remaining movement opportunity. A regular enemy that spends its move arriving adjacent waits until the next turn. A fast enemy arriving on its first step can attack using its remaining step; arriving on its second step leaves no attack that turn. A slow enemy that spends its ready move arriving has no remaining opportunity to attack that turn.
- Once stationed adjacent, every enemy has at most one objective attack per world turn, regardless of movement rate. Fast enemies do not attack twice; slow enemies are not restricted to alternate-turn objective attacks.
- An enemy engaged with the player cannot also attack the orphanage that world turn, including a turn in which either actor disengages. No leftover movement or ended encounter grants a bonus objective attack.
- Resolve objective attacks after combat and the first ticks of newly combat-applied DoT, before end-of-turn spawning. Enemies killed earlier in the turn cannot attack.
- All five proposed prototype roles use the same per-hit objective damage as a testing baseline. Different movement and behavior supply the initial threat differences. Numerical damage and objective health remain unselected, editable test values.

Persistent attacking is an explicitly selected experiment, not validated final balance. Adjacent enemies remain normal occupants and can be intercepted under the encounter rules.

### Remaining Objective Rules

- Restrictions from control effects other than Snare; Snare permits stationary objective attacks, and movement rates alone do not determine stationed attack frequency.
- Objective-attack ordering among several eligible enemies, exact values, and defeat presentation.

## V1 Victory, Defeat, and Restart — Confirmed

Win when the finite spawn sequence is exhausted and no living enemies remain on the board. Persistent objective attackers count as remaining enemies; arriving at the orphanage does not remove them.

Lose immediately when player health or objective health reaches zero. Defeat takes precedence if a final-enemy event would otherwise also satisfy victory. Restart resets the scenario and prototype progression. These outcomes do not decide final-game persistence or what failure means in the fiction.

## Preferred Presentation

Show combat buttons or a panel while keeping the board visible, rather than repeatedly switching to a separate battle screen. This preserves awareness of other threats. Exact interface layout is open; action order is independent of the presentation. An enemy planning disengagement must give an unmistakable warning before the player commits, including the action-order/cancellation consequence. Commit the enemy's intent and destination before player ability selection and retain them for the exchange; show the destination and revalidate it when the ability resolves.

## Proposed Decision Loop

Read approaching threats, choose an interception, use a developing skill combination, then decide whether to finish the enemy or disengage to address another threat. Between engagements, movement and possible field preparation compete for time.

V1 tests one combat round per board turn and includes disengagement. Player-initiated and ongoing exchanges resolve before other enemies move; enemy-initiated first exchanges follow that turn's movement. Either initiator gets a first exchange in the same world turn, even if the player already moved. Remaining phase details, costs, and exit rules are tracked in [[Combat Timing & Actions]]. These prototype baselines do not finalize the released game's timing rules.

## Confirmed Action Order and Enemy Capability

Higher Speed acts first; ties favor the player. Speed changes order rather than action count. The player sees the expected order before committing. See [[Combat Timing & Actions]] for the full rule.

Specific enemy types can attempt and choose to disengage. The earlier fast-plus-disengagement test pairing is under review in [[Prototypes]]. This does not grant escape behavior to all enemies. Disengagement uses the combat action and normal Speed order, with a five-world-turn cooldown testing baseline. Exit priorities, blocked-exit checks, and remaining open details are owned by [[Combat Timing & Actions]].

When a faster actor successfully disengages, cancel the slower actor's pending action if it requires the departed opponent. Valid self-directed actions can still resolve. An opponent-targeted action canceled by successful escape consumes the action but spends no resource cost and starts no cooldown; [[Combat Timing & Actions]] owns the rule.

## Unresolved Encounter Rules

V1 starts with one opponent per encounter. Define targeting, ability costs, enemy responses, victory rewards and additional arrivals. Action order and pending-action handling after successful disengagement are confirmed; other cancellation and disengagement details remain open. Entry positions remain unchanged; ordinary escape exits are adjacent and unoccupied. A Disengager without a legal ordinary exit continues fighting; it cannot use an emergency hop to escape combat. Remaining exit timing and additional-arrival behavior are open. Adjacency does not add an enemy to combat by itself.

The defended objective should create understandable priorities. Exact spawn information, previews beyond the required disengagement warning, and detailed UI layout remain design work.

See [[Skills & Proficiencies]], [[Status Stacking & Control]], and [[Battlefield & Construction]].
