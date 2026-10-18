# Game Design Wiki

Design reference for an untitled, small-scope standalone game. The project is in design and documentation; implementation has not been authorized.

## Current Direction

Move around a board to intercept approaching enemies before they reach a place you must protect. V1 uses one broad gridded corridor with lateral movement; orientation and dimensions remain open. Either side attempting to enter the other's occupied tile begins Final Fantasy-like, menu-based turn-based combat with directly selected abilities. Adjacency alone does not start combat. Initiation costs no turn and leaves both actors on their tiles. Combat buttons on the visible board are the preferred presentation.

At run start, choose a weapon and defensive option. For testing, also choose an accessory with an initial ability. Start with a regular weapon attack and core disengagement; equipment-associated skills improve through use and offer a passive-versus-active choice at level 2. The central appeal is developing a few skills together into distinctive classless combinations. Explore synergy through shared effects and resources, rather than requiring a bespoke unlock for each skill pairing.

Replayability is a priority. A roguelite structure is under consideration; run structure and persistence are unresolved. There are no player-placed attacking towers.

Gameplay and UI are controller-first, with Steam Deck as the primary play device and mobile secondary. The developer also has a controller for their Android tablet. Development is expected mainly on an Android tablet. Editor-based authoring should give the developer direct control over content and supported system behavior; the specific tooling remains open.

## Read the Design

- [[Design Principles]] — project goals, boundaries, and scope.
- [[Art & Enemy Direction]] — selected liminal medieval enemy concepts and preliminary story/presentation context.
- [[Combat Overview]] — board movement, interception, and encounter combat.
- [[Combat Timing & Actions]] — confirmed engagement/initiative rules, V1 clock baseline, and disengagement details.
- [[Skills & Proficiencies]] — use-based development and systemic synergy.
- [[Status Stacking & Control]] — effects that must work across both modes.
- [[Battlefield & Construction]] — proposed field preparation, hazards, and displacement.
- [[Resources]] — proposed harvesting and resource spending.
- [[Run Structure & Progression]] — replayability, persistence, and base development.
- [[Prototypes]] — accepted V1 scope, implementation steps, and evaluation gates; coding is not yet authorized.
- [[Open Questions]] — decisions needed before rules are complete.
- [[Documentation Workflow]] — status labels, preservation, commits, and audits.

Classless Dungeon supplied the starting design reference. This wiki now describes only this game; its original rules and prototype plans are not requirements. Earlier material remains recoverable in Git history. The selected enemy-art direction is recorded in [[Art & Enemy Direction]]; the broader story and presentation remain preliminary. Title, engine, detailed ability roster, and final numerical balance remain open. Selected V1 baselines and content targets are identified in their owning pages.
