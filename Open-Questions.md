[[Home]] > [[Open Questions]]

# Open Questions

Only questions for the current game belong here. A proposal or question is not an approved mechanic. Keep unresolved detailed discussions in conversation until an entry is complete enough to document; the summaries below track their dependencies.

| Topic | Decision needed | Owning page |
| --- | --- | --- |
| Objective | What is protected, how enemies damage it, and what ends the defense. | [[Combat Overview]] |
| Board movement | Broad corridor and occupied-tile contact are agreed; no authored terrain obstructions is the provisional default. Units block one another with no shared occupancy. Fast enemies move two tiles/turn and slow enemies one tile/two turns. Within a movement-priority group, oldest-spawned resolves first and later actors read the updated board, choosing legal alternatives or waiting. Define movement phases/progress, blocked turns, priority between groups, remaining conflict cases, and overtaking-hop eligibility. Hop landing and whole-ready-movement-opportunity cost are agreed for all profiles; slow enemies cannot hop on scheduled waiting turns and return to waiting after a hop. Complete anti-boxing triggers remain open; diagonal detours take preference and cost two legal orthogonal steps with a clear intermediate tile. Also define dimensions/orientation and routes; revisit obstruction persistence if blockers are introduced. Four approach-direction variants are exploratory. | [[Battlefield & Construction]] |
| Enemy roster | Review the earlier three-type target against five proposed movement/behavior cases; separate disengagement from fast movement for baseline comparisons and define any dedicated hopper exception before adopting it. | [[Prototypes]], [[Battlefield & Construction]] |
| Shared clock | V1 tests one complete combat round per board turn; define ordering, movement costs, and simultaneous events. | [[Combat Timing & Actions]] |
| Engagement | Zero-time initiation and retained entry tiles are agreed; Speed-first order and player-favored ties are agreed; resolve changing-Speed timing, action cancellation, enemy responses, and additional arrivals. | [[Combat Overview]] |
| Disengagement | Faster successful escape cancels opponent-dependent actions; valid self-actions still resolve. Normal exits and enemy preferences are agreed, with a player-hop exception and five-turn cooldown baseline. Hop landing is one tile beyond on empty, traversable, in-bounds space. Define success, costs/refunds, cooldown boundaries, sideways ties, intent commitment, escape availability, re-engagement, and fast-enemy decisions. Compare first-exchange escape allowed versus locked. | [[Combat Timing & Actions]] |
| Cross-mode effects | Durations, ticks, stacking, Slow, offscreen kills, and reaction limits. | [[Status Stacking & Control]] |
| Skill development | Roster, useful practice, awards, milestones, acquisition, and loadout limits. | [[Skills & Proficiencies]] |
| Field preparation | Construction inclusion, blocked paths, hazards, and displacement. | [[Battlefield & Construction]] |
| Economy | Harvesting, time cost, currencies, supply, spending, and retention. | [[Resources]] |
| Runs and persistence | Run structure, win/loss, skill retention/reset, and base meta-upgrades. | [[Run Structure & Progression]] |
| Authoring workflow | Editor controls for artist-led system building; Android-tablet authoring/testing with a connected controller, and build delivery. Tooling and mobile release scope need definition and validation. | [[Design Principles]], [[Prototypes]] |
| Story and art | Five enemy concepts are selected; define final designs, presentation, the implications of childlike enemies, and the meaning of failure in the preliminary abbey/orphanage premise. Creature origins remain deliberately ambiguous. | [[Art & Enemy Direction]] |
| Production | Minimum complete game, art requirements, engine, and milestone scope. | [[Design Principles]], [[Prototypes]] |

The developer has requested system-by-system design following the implementation order in [[Prototypes]], starting with board movement and world turns. Implementation itself is not authorized. Walk through the clock, disengagement, and cross-mode status interactions on paper before coding; each changes the value of the others.
