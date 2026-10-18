[[Home]] > [[Open Questions]]

# Open Questions

Only questions for the current game belong here. A proposal or question is not an approved mechanic. Keep unresolved detailed discussions in conversation until an entry is complete enough to document; the summaries below track their dependencies.

| Topic | Decision needed | Owning page |
| --- | --- | --- |
| Objective | Orphanage-wide shared health, persistent adjacent attackers, equal per-hit prototype damage, and V1 outcomes are agreed. Arrival attacks require an unspent movement opportunity; stationed enemies attack at most once per turn regardless of movement rate. Engagement/disengagement prevents an extra objective attack that turn. Define control-effect restrictions, multi-attacker ordering, damage/health values, and presentation. | [[Combat Overview]] |
| Board movement | Group order, oldest-first ties, consecutive fast steps, current-occupancy checks, hop costs, local emergency eligibility, and Hopper preferences are agreed in the owning page. Player movement allows up to two selected orthogonal steps and second-step engagement; ordinary enemies do not avoid the surrounding area. Equal-priority board routes use a fresh 50/50 roll at each choice, after legality checks. Resolve direct-blocker routing, movement phases/readiness, remaining conflicts, dimensions, and orientation. Construction-specific global route blocking is deferred. | [[Battlefield & Construction]] |
| Enemy roster | Reconcile the earlier three-type target with the five selected visual roles. Hop rules are agreed; decide the mechanical test roster without automatically combining fast movement and disengagement. | [[Prototypes]], [[Battlefield & Construction]] |
| Shared clock | Movement finishes before combat; either initiator gets a first exchange that same turn. Established DoT ticks at turn start, combat applications first tick at turn end, and new end-of-turn spawns first move next turn. Objective attacks follow combat and new DoT first ticks, before spawning. Define control-effect restrictions on objective attacks, cooldown ticks, expiration, and remaining simultaneous events. | [[Combat Timing & Actions]] |
| Engagement | Zero-time initiation and retained entry tiles are agreed; Speed-first order and player-favored ties are agreed; resolve changing-Speed timing, action cancellation, enemy responses, and additional arrivals. | [[Combat Overview]] |
| Disengagement | Faster successful escape cancels opponent-dependent actions; valid self-actions still resolve. Normal exits and enemy preferences are agreed, with a five-turn cooldown baseline. A blocked Disengager keeps fighting rather than hopping to escape; it checks for a valid exit before choosing disengagement. Define success, costs/refunds, cooldown boundaries, sideways ties, intent commitment, escape availability, re-engagement, and Disengager decisions. Compare first-exchange escape allowed versus locked. | [[Combat Timing & Actions]] |
| Cross-mode effects | DoT timing is agreed; define durations/expiration, stacking/reapplication, non-DoT timing, Slow, offscreen kill credit, and reaction limits. | [[Status Stacking & Control]] |
| Skill development | Roster, useful practice, awards, milestones, acquisition, and loadout limits. | [[Skills & Proficiencies]] |
| Field preparation | Construction inclusion, blocked paths, hazards, and displacement. | [[Battlefield & Construction]] |
| Economy | Harvesting, time cost, currencies, supply, spending, and retention. | [[Resources]] |
| Runs and persistence | Run structure, win/loss, skill retention/reset, and base meta-upgrades. | [[Run Structure & Progression]] |
| Authoring workflow | Editor controls for artist-led system building; Android-tablet authoring/testing with a connected controller, and build delivery. Tooling and mobile release scope need definition and validation. | [[Design Principles]], [[Prototypes]] |
| Story and art | Five enemy concepts are selected; define final designs, presentation, the implications of childlike enemies, and the meaning of failure in the preliminary abbey/orphanage premise. Creature origins remain deliberately ambiguous. | [[Art & Enemy Direction]] |
| Production | Minimum complete game, art requirements, engine, and milestone scope. | [[Design Principles]], [[Prototypes]] |

The developer has requested system-by-system design following the implementation order in [[Prototypes]], starting with board movement and world turns. Implementation itself is not authorized. Walk through the clock, disengagement, and cross-mode status interactions on paper before coding; each changes the value of the others.
