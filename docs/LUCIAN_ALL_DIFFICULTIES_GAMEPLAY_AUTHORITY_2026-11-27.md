# Lucian — consolidated all-difficulties gameplay authority (2026-11-27)

Explicit owner approval. Design authority only; native implementation and QA pending. All three difficulty teams approved. Shared player level cap **71**; six opponents per tier. This document consolidates trainer authority without replacing independent species/field specifications.

## Trainer
| Pokémon | Level | Nature | Item | Primary | Moves |
|---|---:|---|---|---|---|
| Mr. Mime (lead) | 67 | Timid | Light Clay | Filter | Psychic; Dazzling Gleam; Reflect; Light Screen |
| Espeon | 68 | Timid | Expert Belt | Magic Bounce | Psychic; Shadow Ball; Dazzling Gleam; Morning Sun |
| Slowking | 68 | Calm | Leftovers | Regenerator | Surf; Psychic; Flamethrower; Slack Off |
| Alakazam | 69 | Timid | Twisted Spoon | Magic Guard | Psychic; Focus Blast; Shadow Ball; Calm Mind |
| Gallade | 70 | Adamant | Scope Lens | Sharpness | Psycho Cut; Sacred Sword; Night Slash; Leaf Blade |
| Bronzong -> Mega Bronzong | 71 | Quiet | Bronzongite | Resonant Bell (Mega only) | Psychic Noise; Expanding Force; Gyro Ball; Trick Room |

## Ace Trainer
| Pokémon | Level | Nature | Item | Primary | Moves |
|---|---:|---|---|---|---|
| Mr. Mime (lead) | 69 | Timid | Light Clay | Filter | Dazzling Gleam; Encore; Reflect; Light Screen |
| Espeon | 69 | Timid | Life Orb | Magic Bounce | Psychic; Aura Sphere; Shadow Ball; Morning Sun |
| Slowking | 70 | Relaxed | Leftovers | Regenerator | Surf; Future Sight; Flamethrower; Slack Off |
| Alakazam | 70 | Timid | Focus Sash | Magic Guard | Expanding Force; Focus Blast; Shadow Ball; Calm Mind |
| Gallade | 71 | Adamant | Expert Belt | Sharpness | Psycho Cut; Sacred Sword; Night Slash; Swords Dance |
| Bronzong -> Mega Bronzong | 71 | Quiet | Bronzongite | Resonant Bell (Mega only) | Psychic Noise; Expanding Force; Gyro Ball; Trick Room |

## Pro Trainer
| Pokémon | Level | Nature | Item | Primary | Moves |
|---|---:|---|---|---|---|
| Mr. Mime (lead) | 71 | Timid | Light Clay | Filter | Dazzling Gleam; Encore; Reflect; Light Screen |
| Sopranice | 71 | Timid | Throat Spray | Snow Song | Hyper Voice; Psychic Noise; Alluring Voice; Sparkling Aria |
| Wyrdeer | 71 | Brave | Sitrus Berry | Intimidate | Psyshield Bash; Double-Edge; Earthquake; Megahorn |
| Alakazam | 71 | Timid | Focus Sash | Magic Guard | Expanding Force; Focus Blast; Shadow Ball; Calm Mind |
| Gallade | 71 | Adamant | Life Orb | Sharpness | Psycho Cut; Sacred Sword; Night Slash; Swords Dance |
| Bronzong -> Mega Bronzong | 71 | Quiet | Bronzongite | Resonant Bell (Mega only) | Psychic Noise; Expanding Force; Gyro Ball; Trick Room |

## Innates and species authority (all tiers)
Mr. Mime: Screen Cleaner/Friend Guard/Synchronize. Espeon: Forewarn/Own Tempo/Inner Focus. Slowking: Own Tempo/Natural Cure/Forewarn. Alakazam: Forewarn/Telepathy/Psychic Surge. Gallade: Inner Focus/Technician/Scrappy. Wyrdeer: Cud Chew/Forewarn/Synchronize. Sopranice: Amplifier/Resonance/Beautiful Music. Mega Bronzong: Levitate/Heatproof/Analytic. Preserve regular Bronzong and all historical primary options. Bronzongite is historical item name; final native binding pending.
Wyrdeer Normal/Psychic, 525 BST 103/105/72/105/75/65; selectable Intimidate/Sap Sipper/Frisk, historical Batch005 all four approved attacks present. Stantler evolves by level up knowing Psyshield Bash; no species changes.
Sopranice Ice/Psychic, 550 BST 75/50/75/135/125/90; Jynx level 45; Snow Song/Psychic Surge/Reverberate primaries; approved Snow Song converts Normal sound moves to Ice, 1.2x damaging sound power and 20% Frostbite chance. Preserve approved innate and status contracts, historical art R1028 and no Mega Sopranice.
Mega Bronzong Steel/Psychic 600 BST 67/109/156/109/126/33; Resonant Bell Psychic moves also sound, damaging Psychic power 1.3x, no double bonus; preserve Soundproof, normal sound rules, Stage11R1 art and ordinary Bronzong.

## Protected fields
Premonition activates once at battle opening: damaging moves ignore positive and negative Accuracy and Evasion stat-stage contributions, preserve base accuracy, ordinary other modifiers, status moves, OHKO rules, actual accumulated stages, immunities, Protect and semi-invulnerability; no held-item reveal.
Dimensional Collapse activates once on Lucian Mega Evolution: Psychic effectiveness against Dark type component 0.5x rather than 0x, Steel component 1x rather than 0.5x. Other type interactions, Soundproof, ability immunities, defensive mechanics and ordinary Dark attacks unchanged. Both fields symmetric, protected from ordinary clearing, independent standard difficulty timers; exact duration table unresolved. No automatic Trick Room or protected Psychic Terrain.

## Adaptive AI
Trainer: screens, fast special offense, defensive pivot, physical Gallade pressure, tactical Trick Room.
Ace: Mr. Mime screens/Encore using observed moves; Slowking Future Sight and pivot to advantageous matches including Gallade; special pressure from Espeon/Alakazam; Mega activates Dimensional Collapse, chooses Trick Room when favorable.
Pro: Preparation (Mr. Mime screens/Encore); Frozen Opera (Sopranice sound damage/status pressure); Psychic Guardian (Wyrdeer switches against appropriate known Ghost threats and Intimidate physical threats); Calculated Assault (Alakazam and Gallade special/physical offense); Reality Collapse (Mega Bronzong activates field and tactical Trick Room). These are roles, not a forced sequence after lead. Use legitimate known battle information, never inspect player's selected action. Avoid unnecessary Trick Room while faster allies retain advantageous matchups. Normal grounding: Levitate normally prevents grounded terrain benefits including enhanced Expanding Force. Preserve ordinary Psychic Surge and global innate toggle.

## Source authority and preservation
Trainer e20ec6ba1e5577700cfc98b910e4e588291abbe8; Ace 1864972cb48c0ef6a88fcb0a39cf8e6139d6c574; Sopranice 6bbe1a30272735cb9825ad670bc33ad25aa69413; Mega Bronzong afdaf71951fbaffcd96c6031a6a9218115c4ecba; Premonition 96b3d6c46c8bc51169f0740d48cd6ad027458216; Dimensional Collapse a3050bee1d8332c1b93bca73115e1e0f0a517f7a. Preserve all six source docs, Flint def2c4483463789cacf47dd7a637584bf8db2b29 and all previous species/artwork approvals. No implied new artwork, balance or species decisions.

## Native QA
Verify move access and final parameters, EV/IV pending, items/form/stone, DS icon/animation/art readiness, screen timing and Screen Cleaner/Friend Guard singles scope, Encore and legitimate AI, Regenerator/Natural Cure, Future Sight delayed damage and field timing, Cud Chew berry reuse, Intimidate and Psyshield Bash, sound classification/conversion/power stacking, status rolls, immunities, bleed/Frostbite status routing and cures, Beautiful Music, Throat Spray, sound targeting and Substitute, global innate toggle and suppression, Psychic Terrain grounding, Magic Guard/Focus Sash, Sharpness/Technician, Analytic/Trick Room/Gyro Ball, both independent protected timers and counterplay. Historical R8 status source is not combined native compile or runtime acceptance. No GitHub Actions, main changes, production IDs, purchases, native runtime edits, artwork changes or playable ROM modifications.
