# Cynthia — consolidated six protected Champion trials (2026-11-27)

Owner-approved design authority. All six individual field approvals remain authoritative; this consolidated record reconciles their final difficulty assignment and interactions. No runtime implementation or native QA acceptance is claimed.

| Pokémon | Protected advantage | Trainer | Ace Trainer | Pro Trainer | Trigger |
|---|---|---|---|---|---|
| Spiritomb | Cursed Souls | Yes | Yes | Yes | First deployment |
| Roserade | Garden of Thorns | No | No | Yes | First deployment |
| Togekiss | Heavenly Blessing (revised) | No | No | Yes | First deployment |
| Lucario | Aura Mastery | No | Yes | Yes | First deployment |
| Mega Milotic | Sacred Sanctuary | Yes | Yes | Yes | Successful Mega Evolution |
| Garchomp | Relentless Assault | No | Yes | Yes | First deployment |
| Total | | 2 | 4 | 6 | |

## Approved mechanics and exact source authorities
- Cursed Souls: 1/16 maximum HP end-turn damage after successfully using a status move, once per Pokémon per turn; preserve failed-move exclusion, Magic Guard and indirect-damage protections. Commit 33a56746ecfb1776f548842ea282ef81529def72.
- Garden of Thorns: successful special damaging attacks inflict eligible three-turn binding, 1/16 max HP residual per turn, no refresh or stacking; preserve normal trapping immunities, escape and residual-damage counterplay. Binding duration distinct from field duration; ownership, source departure and expiry ordering require native reconciliation. Commit 1a45eab94cfdabd23d8f09240ba223da507c40c2.
- Heavenly Blessing: neutral/resisted damaging attacks 0.8x, super-effective attacks unchanged; preserve immunity, eligible multiplicative defensive effects, fixed damage and residual exclusions. Revised commit d7769ba96d5d31dc6d25f0db0a88529c82dfa204 supersedes original super-effective damage reduction; original history retained.
- Aura Mastery: damaging attacks ignore positive target Defense/Special Defense stages for applicable calculation, preserve stored and negative stages; successful super-effective damaging attacks grant attacker +1 Speed once per move, not per target or hit, normal stat caps/restrictions. Commit 525187ed8135ae4a9ff0a6b6b12fa766d7d4c645.
- Sacred Sanctuary: end-turn passive 1/16 max HP recovery for eligible active Pokémon; ordinary healing prevention, cap, no revival, additive eligible passive sources, no Divine Elegance multiplier or recursion. Commit 5c18fdc235c81e5ac8e852ff4ae3db91c5572081.
- Relentless Assault: direct eligible damage 1.3x versus targets at/below half HP immediately before each hit; no retroactive bonus, fixed damage or indirect damage change; preserve immunity, protection and defensive abilities. Commit 8b35078a9e43b257e58d7977ab74f86b83c528be.

## Shared behavior
Symmetric fields, independent protected difficulty-based timers, one-time Cynthia-specific activation, no switching refresh, no ordinary clearing, preserve weather and terrain. Effects may overlap while their independent timers remain active. Exact standard duration table has not been verified and is not invented here. Curse/binding and sanctuary are separate residual events; no cancellation shortcut or revival. Heavenly Blessing and Relentless Assault stack multiplicatively (0.8*1.3=1.04 of ordinary neutral/resisted direct damage); Aura Mastery Speed reward remains based on actual super-effective matchup, not numeric damage multiplier. Preserve normal type, ability, item, move, stat-stage, healing and trapping rules, except explicit approved modifications. Do not introduce unapproved special AI privileges or hidden one-sided effects.

## Roster and remaining gates
Preserve historical six-species roster Spiritomb/Roserade/Togekiss/Lucario/Mega Milotic/Garchomp, Mega Milotic gameplay authority b4854107617b8027e8b2c1bde9f11490e3f75dc2 (Water/Fairy 640 BST, Divine Elegance, Marvel Scale/Competitive/Serene Grace, Bold, Miloticite, Scald/Moonblast/Calm Mind/Recover), Garchomp highest-level signature ace on all tiers, identical player level cap across tiers. Numerical cap, team sets/levels, EV/IV and AI details remain separate review. Do not infer additional artwork or species approvals.
Native QA: all six individual test contracts, exact duration/activation/end-turn ordering, overlapping and expired fields, actual successful-hit and damage classification, per-hit thresholds and once-per-move Speed, bind ownership/escape, status/healing/residual interactions, all difficulty tiers, innate toggle and applicable suppression, adaptive AI without player-action reading, save/battle state compatibility, battle UI and meaningful counterplay; combined balance and emulator verification required. No GitHub Actions, main changes, production IDs, purchases, native runtime edits, artwork changes or playable ROM modifications.
