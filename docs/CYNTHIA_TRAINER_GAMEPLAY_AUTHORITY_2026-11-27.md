# Cynthia — Trainer difficulty gameplay authority (2026-11-27)

Explicit owner approval. Design authority only; native implementation and QA pending.

## Global Champion rules
Shared player level cap 75 for Trainer, Ace Trainer and Pro Trainer. Preserve the historical six-species roster and Garchomp as uniquely highest-level signature ace on all three tiers. Mega Milotic is the Champion Mega, not Mega Garchomp. Other difficulty team levels, sets and AI details remain separate review.

## Approved Trainer team
| Pokémon | Level | Nature | Held item | Primary | Moves | Innates |
|---|---:|---|---|---|---|---|
| Spiritomb | 71 | Bold | Leftovers | Pressure | Dark Pulse; Shadow Ball; Pain Split; Confuse Ray | Cursed Body; Unnerve; Magic Guard |
| Roserade | 72 | Timid | Black Sludge | Natural Cure | Giga Drain; Sludge Bomb; Shadow Ball; Toxic Spikes | Chlorophyll; Toxic Chain; Flower Veil |
| Togekiss | 72 | Modest | Sitrus Berry | Serene Grace | Air Slash; Moonblast; Aura Sphere; Roost | Healer; Aroma Veil; Inner Focus |
| Lucario | 73 | Naive | Expert Belt | Adaptability | Aura Sphere; Meteor Mash; Extreme Speed; Dragon Pulse | Justified; Scrappy; Combat Specialist |
| Mega Milotic | 74 | Bold | Miloticite | Divine Elegance | Scald; Moonblast; Calm Mind; Recover | Marvel Scale; Competitive; Serene Grace |
| Garchomp | 75 | Jolly | Yache Berry | Rough Skin | Draconic Fangs; Tectonic Fangs; Stone Edge; Crunch | Battle Armor; Strong Jaw; Inner Focus |

Select existing regular species primaries, preserve all historical species ability options and innate toggle. Mega Milotic row describes Mega state; start as regular Milotic with approved stone and normal transformation, preserve regular Milotic package pending historical reconciliation. Preserve Mega Milotic authority b4854107617b8027e8b2c1bde9f11490e3f75dc2. Draconic Fangs and Tectonic Fangs refer to existing Mercury MOVE_DRACONIC_FANGS and MOVE_TECTONIC_FANGS candidates, historical physical Dragon/Ground 85 power, Strong Jaw eligibility subject to native validation. No unapproved learnset changes.

## Trainer battle behavior
Spiritomb opening lead; intelligent type matchups and ordinary adaptive switching, no mandatory post-lead order, hidden player-action reading or special AI privileges. Preserve Garchomp as highest-level ace. Cursed Souls activates on Spiritomb first deployment, Sacred Sanctuary on successful Milotic Mega Evolution; only these two fields are enabled in Trainer. Preserve full six-field 2/4/6 difficulty distribution and Champion's Fallen Guardians (consolidated authority commit 9e9f1733f998db82d535e540507bf6b268315232): symmetric independent protected timers, end on associated Cynthia member fainting or timer expiry, no refresh or reactivation, preserve earned stages and ordinary remaining binds. Magic Guard protects Spiritomb from eligible indirect curse damage when innate enabled. No extra field on Garchomp in Trainer. Exact timer lengths, EV/IV and native AI implementation remain unresolved; no inferred approval of other teams.

## Native QA
Validate exact move/ability/item/species binding and legal access (including Roserade's four moves, imported fangs and Mega Milotic's four moves), ordinary damage and secondary effect behavior, held items, innate toggle, regular-to-Mega transformation, player cap enforcement, level progression, adaptive AI, all approved field triggers and termination including faint-before-Mega and same-species identity, exact timing and meaningful counterplay. Preserve prior artwork, existing sprite decisions, species and all historical mechanics. No GitHub Actions, main changes, production IDs, purchases, runtime edits or playable ROM modifications.

Permanent regular Lucario innate revision: see docs/LUCARIO_COMBAT_SPECIALIST_GAMEPLAY_AUTHORITY_2026-11-27.md (d6f018632af4c64d8d0b9c7ffc981e379b9ebe42). No moveset or other species changes.
