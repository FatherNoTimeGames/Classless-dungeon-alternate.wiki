[[Home]] > [[Documentation Workflow]]

# Documentation Workflow

## Decision Status

- **Confirmed Rule / Direction:** Explicitly agreed by the developer. A direction may still need detailed rules.
- **Testing Baseline:** A clearly labeled provisional model or value intended for experimentation. Mark untested proposals honestly.
- **Open Question / Proposal:** Unresolved; recommendations are not decisions.
- **Deferred Feature:** Intentionally postponed. Do not imply the feature was adopted for release.
- **Excluded Feature:** Explicitly outside the game or authorized work.

## Working Process

Read relevant current pages before recommending changes. Use a flexible discussion structure; the earlier exactly-two-questions cadence is superseded. Explain recommendations, gameplay value, costs, tradeoffs, and dependent decisions without drawing out concept exploration.

Automatically document complete agreed entries and update directly affected pages together. Keep incomplete detailed rules in conversation. Concise summaries may identify an open topic without pretending it is a complete specification.

Use one primary page per topic, clear links, and concise game-design language. Preserve confirmed decisions and rationale when revising. Implementation, scaffolding, asset generation, and playable prototypes require explicit authorization.

## Commit and Push

Before every documentation commit, review the actual diff for accidental deletions, status changes, contradictions, and broken dependencies. Commit and push completed documentation to `FatherNoTimeGames/Classless-dungeon-alternate.wiki.git`; verify the remote before pushing. Never modify the original project/wiki.

Perform a full consistency and preservation audit after every ten wiki commits, and sooner after a major reorganization. Use the latest commit whose subject begins `Audit wiki checkpoint` as the counting baseline. Compare with the previous checkpoint and Git history; check navigation, status labels, omissions, preserved decisions, and cross-page rules. An audit must not silently settle mechanics.

## Reorganization Record

This rewrite replaces the imported Classless Dungeon reference wiki with pages for the current game. Previous material and earlier concept discussions remain recoverable at pre-rewrite commit `0baf99e4b215337ebc9fdf29620e4dab971d384b` and earlier history; a verified local archive was also retained before editing.

The rewrite's `Audit wiki checkpoint` commit begins the new audit interval. Its audit covers every retained page, navigation, decision preservation, and the boundaries between agreed direction and proposals. It does not validate gameplay or publish untested timing/economy rules as confirmed.

## Latest Full Audit

The ten-commit interval after checkpoint `0f192fa` was reviewed through this checkpoint update. All 14 Markdown pages and navigation were checked against that checkpoint, subsequent commits, and developer clarifications. The review covers routing randomness, persistent orphanage attacks and outcomes, escape commitment/cooldowns, Snare readiness, independent DoT instances/icons, corrected combat order, and equipment-driven progression.

Preserved timing: player-initiated/ongoing combat precedes other enemy movement; enemy-initiated first exchanges follow that turn's movement; a new DoT first ticks immediately after its exchange and later at turn beginnings. Persistent attackers use the agreed arrival cost, once-per-turn stationed rate, and encounter exclusion. No audit change replaces those confirmed rules.

This update records the new equipment-first opening, level-two passive/active choices, persistent capped Guard, and action-only prototype skill costs. Earlier three-starting-action targets are explicitly under review; no replacement passives or immediate Bleed/Snare/Guard buttons are assumed. The sickle active's reduced direct damage plus Bleed remains a proposal. Shield practice, rope access/use/practice, starting disengagement access, later unlocks, XP, final content roster, and final persistence remain open. Snare expiration relative to the corrected combat/movement cadence requires paper validation without silently changing its defined timing.

Checks preserve project independence, artist-led authoring, controller-first input, the selected enemy-art concepts, existing prototype boundaries, and Git recoverability. All pages remain reachable and no files were deleted. No implementation, gameplay validation, or escape guarantee is claimed. This commit starts the next audit interval.
