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

## Design Priorities

Favor meaningful combinations, readable consequences, simple data-driven content authoring, reusable assets, automated checks, and a small number of reusable systems. Procedural content must justify its engineering, testing, and balance costs; it is not automatically cheaper.

Vampire Survivors' early versions, Ball x Pit, and Loop Hero are references for design strengths, not templates. Consider audience appeal and a clear presentation hook without assuming commercial success.

## Scope Status

| Classification | Current status |
| --- | --- |
| Essential direction | Board interception, a defended objective, direct turn-based encounter choices, use-based skill development, and replayable classless combinations. Exact release requirements remain to be defined. |
| Optional candidates | Field construction, hazards, and harvesting are under discussion. Their place in the minimum game is not decided. |
| Deferred | No expansion feature list has been committed. Validate the core loop before adding content breadth. |
| Excluded | Player-placed attacking towers; modifications to the original Classless Dungeon repository/wiki; unapproved implementation or asset generation. |

Shared timing, disengagement rules, displacement behavior, resource economies, base meta-upgrades, and run persistence remain proposals or open work in their owning pages.

## Project Independence

Changes belong only in `FatherNoTimeGames/Classless-dungeon-alternate` and its wiki. Never push to the original project's repository or wiki, and do not synchronize the projects automatically.

Direct turn-based choices supersede the earlier automatic-combat and occasional-intervention assumptions. Earlier concept pitches are preserved in history, not part of the current game.

See [[Documentation Workflow]] for decision and publication rules.
