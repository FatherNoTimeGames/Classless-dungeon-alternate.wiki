[[Home]] > [[Design Principles]]

# Design Principles

## Independent Project Brief — Confirmed

- Explore a small standalone game using the strongest Classless Dungeon concepts; do not assume a genre or reproduce the original feature list.
- Target approximately 3–6 months of part-time solo development as a preliminary feasibility constraint, subject to reassessment once a concept is defined. Time, budget, and AI usage are limited resources.
- Prioritize a finishable scope, a strong repeatable loop, combinations and systemic depth, efficient production, and a plausible commercial release. A first release must be complete without future expansions.
- Use procedural systems only where their variety justifies authoring, engineering, balancing, and testing costs. Do not assume procedural content is cheaper.
- Do not depend on additional paid APIs, services, contractors, or expensive assets.
- Vampire Survivors' early versions, Ball x Pit, and Loop Hero are references for design strengths, not templates or genre commitments.

## Current Direction — Confirmed

- **Format:** Roguelike-style board movement selects engagements. Contact with an enemy begins Final Fantasy-like encounter combat with direct ability selection; the intended format is not movement and ability attacks on one tactical combat grid.
- **Defense premise:** Protect one place. There are no player-placed attacking towers. Field construction, hazards, displacement, harvesting, and resource-funded base meta-upgrades are being explored, not yet specified or adopted as complete systems.
- **Priority:** Replayability. A roguelite structure is under consideration, not a finalized run or persistence model.
- **Design interest:** Skills developing through use and combining into distinctive classless play. Attribute growth is not the central appeal.

The developer reset the earlier concept exploration after scope expanded. The concepts and choices below are preserved as history, not automatic requirements for this direction. Mechs are an interest, not a current requirement. Ability lists, skill interactions, progression timing, detailed encounter rules, permanent unlocks, and the selected game concept remain open. In particular, combat-to-board time advancement, disengagement, and status behavior across both modes remain unresolved. Proposed systemic interactions are still in discussion.

## Earlier Exploration — Historical

### Earlier Experience Choices

- **Primary mastery:** Assembling combinations.
- **During play:** Occasional consequential interventions.
- **Key appeal to preserve in concept exploration:** A few chosen skills improve through use together and combine into distinctive classless combat synergies. Skill-driven attribute growth is not the main attraction, particularly with a single character. The standalone adaptation, progression ownership, persistence, and exact interaction/unlock mechanics remain open.
- **Combination structure:** Select components under a small capacity limit. Spatial placement and connection are not the initial basis for combination building; component types and the capacity model remain open.
- **Threat responses:** Threats generally permit several effective responses with different strengths and costs, rather than requiring a particular counter.
- **Interventions:** Primarily direct tools already operating in the build, such as their target, timing, or resource commitment. This is a relationship between build and control, not a commitment to any specific example mechanic.

These choices establish the intended player experience, not a selected game concept. They do not yet specify automated behavior, intervention types, real-time pacing, run structure, or permanent progression.

### Earlier Concept Candidate Status

**Historical status before the reset:** The Ward Engine was a leading candidate, not a selected concept. Its proposed premise is defending a magical engine assembled from a limited selection of components, with mostly automatic operation and occasional interventions directing those components. This is an exploratory pitch, not an agreed feature list or production plan. Evaluate how use-based skill progression and classless combat could fit before selecting it.

## Open Design Work

Compare genuinely different formats before choosing a concept. Evaluate the core decisions, reusable mechanics, implementation and art workload, procedural opportunities, balance/testing costs, replayability, audience, and major risks. The developer makes the final selection.

Once selected, define the minimum complete game and classify features as Essential, Optional, Deferred, or Excluded. Establish milestone-based production steps and explicit scope/AI-usage review points. The first playable milestone must test the core loop before substantial content or presentation work.

## Design Workflow — Confirmed

- Remain in design/documentation mode until implementation is explicitly requested. Do not code, scaffold, generate assets, or build prototypes yet.
- Reread relevant wiki pages before recommending changes. Use a flexible discussion structure that advances concept exploration without drawing out preliminary questions. Ask focused questions when useful and explain recommendations, costs, tradeoffs, and scope implications. The earlier exactly-two-questions cadence is superseded. Recommendations remain unconfirmed until agreed.
- Document complete agreed entries automatically, update their direct dependencies, review the actual diff for preservation and consistency, then commit and push to this alternate wiki. Keep incomplete entries in discussion.
- Distinguish Confirmed Rules, Testing Baselines, Open Questions, and Deferred Features. Preserve relevant prior decisions and rationale; use concise documentation and prefer existing pages.
- Verify the destination remote before the first push. Never modify or push to the original project's repository/wiki. Audit consistency and preservation across the whole wiki after every ten wiki commits.

## Inherited Classless Dungeon Principles — Reference

The following source principles are preserved for evaluation. They are not automatically mandatory mechanics, presentation requirements, or scope commitments for the standalone game.

- **Systems Mastery Over Narrative:** Prioritize understanding, optimizing, and executing interacting systems. Lore provides context rather than the main motivation.
- **Transparency Over Mystery:** Make mechanics, probabilities, Tactical Directives, and enemy patterns inspectable and predictable. Avoid hidden RNG and opaque formulas.
- **Engineering Satisfaction Over Power Fantasy:** Reward preparation and tactical execution rather than stat inflation or gear-score gates.
- **Deliberate Pacing:** Reward reading telegraphs, managing cooldowns, and positioning. RTwP supports considered decisions rather than twitch-dependent combat.
- **Meaningful Failure:** Failure can cost loot and resources but should rarely erase progress. Preserve valuable builds; avoid permadeath-driven anxiety. Recovery remains possible and costly. See [[Hub & Persistence]].
- **Manageable Frustration & Fair Balance:** Make difficulty a fair, understandable systems problem. Balance rigorously because losses have consequences. Explain failures so players can revise strategy and Directives.
- **Build Expression Through Constraints:** Derive roles from equipment, skills, and Directives. Resource pools, GCD, and slot limits create meaningful trade-offs.
- **Party AI as an Extension of Player Intent:** Execute valid player-authored logic reliably. Strategic failures should reveal problems in the plan rather than unreliable AI execution.
- **PS1 Grit ≠ Jank:** Use low-poly visuals and textured surfaces without sacrificing technical quality. Keep silhouettes, telegraphs, and UI high-contrast and readable. See [[Art & Audio Direction]].
- **Readability Trumps Realism:** Every visual/audio cue must communicate actionable information. Prioritize AoE indicators, cast bars, status icons, and logs over scenery and particles.
- **Invariant Telegraphs:** No skill or other mechanic modifies telegraphs. Their readability and communicated attack information are never progression rewards or penalties. Intel and Encyclopedia knowledge provide context without changing the live telegraph.
- **Silence & Atmosphere Over Exposition:** Use blank-slate recruits and minimal dialogue. Convey tone through environments, ambient sound, and mechanical feedback rather than voice lines or cutscenes.
