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

The ten-commit interval after checkpoint `16e0746` was reviewed through this checkpoint update. All 14 Markdown pages, navigation, and changes since that checkpoint were checked against the recorded decisions and discussion. Coverage includes separate occupancy, fast/slow rates, legal diagonal detours, movement groups and oldest-first ties, hop readiness and eligibility, selected enemy concepts, two-step player movement, and ordinary objective-focused routing.

Corrections propagate the new player movement allowance across movement, timing, and prototype pages. They also reconcile stale fast-plus-disengagement claims with the roster review and preserve the developer's earlier revision: a blocked Disengager continues fighting rather than using an emergency combat-escape hop. Prior rules remain recoverable in history.

Directional randomness, direct-player-blocker routing, combined movement/encounter sequencing, cooldown boundaries, final roster, progression, and economy remain open. The possible future dash is exploratory. Core skill-combination goals, controller-first artist-led authoring, project independence, and prototype deferrals remain intact. No implementation, gameplay validation, or escape guarantee is claimed. This commit starts the next audit interval.
