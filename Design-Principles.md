[[Home]] > [[Design Principles]]

# Design Principles

## Confirmed Project Brief

- Make a focused standalone game that a solo developer can realistically complete and release.
- Prioritize replayability, a satisfying repeatable loop, and depth from interacting systems rather than extensive handcrafted content.
- Develop a few skills through use into classless combinations. Skill-driven attribute growth is not the main attraction.
- Use direct ability selection in turn-based encounters. Board movement determines which enemies the player engages while protecting one place.
- Do not include player-placed attacking towers. Hazardous constructions are a separate proposal.
- Treat development time, budget, and AI usage as limited resources. Do not assume additional paid APIs, services, contractors, or expensive assets.
- Keep the game complete and satisfying at first release. Future expansion must not be necessary to finish it.

The preliminary 3–6-month part-time target is a feasibility reference, not a schedule commitment. The developer prefers concept exploration over detailed hours estimation at this stage.

## Developer Workflow and Platforms

- The developer is primarily an artist who enjoys building systems and understands their logic, without coding experience. They want direct, understandable control over content and system configuration rather than depending on AI for every change.
- Editor authoring is a production requirement to design around. The specific fields, tools, supported behaviors, and custom-editor scope remain open; this does not approve a general-purpose game editor.
- **Input priority:** Controller-first gameplay and UI. Steam Deck-first expresses this input preference; it is not a separate handheld-specific production program.
- **Primary play device:** Steam Deck. Mobile is secondary, and the developer has a controller that connects to their Android tablet. Mobile release timing and touch-specific support remain open.
- **Expected primary development device:** An Android tablet. Authoring, testing, input, and build delivery need a usable workflow on that device; this has not yet been validated.

Engine selection and the implementation of editor tools remain unresolved. Earlier proposals to drop artist-oriented tools or replace the controller-first priority were recommendations, not adopted decisions.

## Design Priorities

Favor meaningful combinations, readable consequences, simple data-driven content authoring, reusable assets, automated checks, and a small number of reusable systems. Procedural content must justify its engineering, testing, and balance costs; it is not automatically cheaper.

Vampire Survivors' early versions, Ball x Pit, and Loop Hero are references for design strengths, not templates. Consider audience appeal and a clear presentation hook without assuming commercial success.

## Scope Status

| Classification | Current status |
| --- | --- |
| Essential direction | Board interception, a defended objective, direct turn-based encounter choices, use-based skill development, and replayable classless combinations. Exact release requirements remain to be defined. |
| Optional candidates | A fixed hazard and displacement are optional follow-up tests after the V1 core loop. Final release scope remains open. |
| Deferred | V1 postpones player construction, harvesting, base meta-upgrades, procedural maps, a large equipment system, polished art, and final persistence. This is not their exclusion from the eventual game. |
| Excluded | Player-placed attacking towers; modifications to the original Classless Dungeon repository/wiki; unapproved implementation or asset generation. |

[[Prototypes]] owns the accepted V1 scope and ordered implementation plan. V1 tests a shared clock and includes disengagement and use-based skill development; detailed mechanics remain open. Displacement behavior, resource economies, base meta-upgrades, and final run persistence are not finalized.

## Art Direction

[[Art & Enemy Direction]] owns the selected liminal medieval Christian enemy concepts and preliminary abbey story/presentation context. Visual exploration does not expand V1 beyond its existing scope or authorize asset generation.

## Project Independence

Changes belong only in `FatherNoTimeGames/Classless-dungeon-alternate` and its wiki. Never push to the original project's repository or wiki, and do not synchronize the projects automatically.

Direct turn-based choices supersede the earlier automatic-combat and occasional-intervention assumptions. Earlier concept pitches are preserved in history, not part of the current game.

See [[Documentation Workflow]] for decision and publication rules.
