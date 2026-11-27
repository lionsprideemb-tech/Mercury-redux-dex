# Cynthia — consolidated all three difficulty gameplay authority (2026-11-27)

Explicit owner approval of Pro Trainer team and expert adaptive AI; consolidates the previously approved Trainer and Ace Trainer teams without changing their sets. Design authority only; native implementation and QA pending.

Shared player level cap **75** in all three tiers. Preserve historical six-member roster, Spiritomb opening lead, Garchomp uniquely highest-level signature ace, Mega Milotic as sole Champion Mega. No mandatory post-lead order.

## Trainer
| Pokémon | Level | Nature | Held item | Primary | Moves | Innates |
|---|---:|---|---|---|---|---|
| Spiritomb | 71 | Bold | Leftovers | Pressure | Dark Pulse; Shadow Ball; Pain Split; Confuse Ray | Cursed Body; Unnerve; Magic Guard |
| Roserade | 72 | Timid | Black Sludge | Natural Cure | Giga Drain; Sludge Bomb; Shadow Ball; Toxic Spikes | Chlorophyll; Toxic Chain; Flower Veil |
| Togekiss | 72 | Modest | Sitrus Berry | Serene Grace | Air Slash; Moonblast; Aura Sphere; Roost | Healer; Aroma Veil; Inner Focus |
| Lucario | 73 | Naive | Expert Belt | Adaptability | Aura Sphere; Meteor Mash; Extreme Speed; Dragon Pulse | Justified; Scrappy; Combat Specialist |
| Mega Milotic | 74 | Bold | Miloticite | Divine Elegance | Scald; Moonblast; Calm Mind; Recover | Marvel Scale; Competitive; Serene Grace |
| Garchomp | 75 | Jolly | Yache Berry | Rough Skin | Draconic Fangs; Tectonic Fangs; Stone Edge; Crunch | Battle Armor; Strong Jaw; Inner Focus |

## Ace Trainer
| Pokémon | Level | Nature | Held item | Primary | Moves | Innates |
|---|---:|---|---|---|---|---|
| Spiritomb | 73 | Bold | Leftovers | Prankster | Dark Pulse; Shadow Ball; Pain Split; Disable | Cursed Body; Unnerve; Magic Guard |
| Roserade | 73 | Timid | Focus Sash | Natural Cure | Giga Drain; Sludge Bomb; Toxic Spikes; Spikes | Chlorophyll; Toxic Chain; Flower Veil |
| Togekiss | 74 | Timid | Heavy-Duty Boots | Serene Grace | Air Slash; Moonblast; Aura Sphere; Nasty Plot | Healer; Aroma Veil; Inner Focus |
| Lucario | 74 | Jolly | Life Orb | Adaptability | High Jump Kick; Meteor Mash; Bullet Punch; Earthquake | Justified; Scrappy; Combat Specialist |
| Mega Milotic | 74 | Bold | Miloticite | Divine Elegance | Scald; Moonblast; Calm Mind; Recover | Marvel Scale; Competitive; Serene Grace |
| Garchomp | 75 | Jolly | Yache Berry | Rough Skin | Draconic Fangs; Tectonic Fangs; Stone Edge; Swords Dance | Battle Armor; Strong Jaw; Inner Focus |

## Pro Trainer — approved
| Pokémon | Level | Nature | Held item | Primary | Moves | Innates |
|---|---:|---|---|---|---|---|
| Spiritomb | 74 | Bold | Leftovers | Prankster | Dark Pulse; Shadow Ball; Pain Split; Disable | Cursed Body; Unnerve; Magic Guard |
| Roserade | 74 | Timid | Focus Sash | Natural Cure | Giga Drain; Sludge Bomb; Shadow Ball; Toxic Spikes | Chlorophyll; Toxic Chain; Flower Veil |
| Togekiss | 74 | Timid | Heavy-Duty Boots | Serene Grace | Air Slash; Moonblast; Flamethrower; Nasty Plot | Healer; Aroma Veil; Inner Focus |
| Lucario | 74 | Jolly | Life Orb | Adaptability | High Jump Kick; Meteor Mash; Bullet Punch; Earthquake | Justified; Scrappy; Combat Specialist |
| Mega Milotic | 74 | Bold | Miloticite | Divine Elegance | Scald; Moonblast; Calm Mind; Recover | Marvel Scale; Competitive; Serene Grace |
| Garchomp | 75 | Jolly | Yache Berry | Rough Skin | Draconic Fangs; Tectonic Fangs; Stone Edge; Swords Dance | Battle Armor; Strong Jaw; Inner Focus |

## Species preservation
Preserve all historical species packages and selected primary abilities, innate toggle, existing learnsets and artworks. Regular Lucario's current permanent authority d6f018632af4c64d8d0b9c7ffc981e379b9ebe42: Justified / Scrappy / Combat Specialist; 1.3x eligible punch/kick damage, no duplicate multiplier, no Striker or Sharpness on regular Lucario. No alterations to Riolu or either Mega Lucario. Mega Milotic authority b4854107617b8027e8b2c1bde9f11490e3f75dc2: Water/Fairy 640 BST (95/60/109/135/155/86), Divine Elegance 25% actual Water/Fairy attack damage recovered and 1.3x direct move healing only; Marvel Scale/Competitive/Serene Grace. Start as regular Milotic with Miloticite, reconcile native stone/form and ordinary species ability routing, no unapproved changes. Garchomp existing Dragon/Ground 600 BST, Battle Armor/Strong Jaw/Inner Focus; Draconic Fangs and Tectonic Fangs existing symbolic move candidates, verify native access/parameters/flags. No new learnset access inferred.

## Protected advantages
Consolidated six-trial authority 624ecb7ee4f1dea9b1cf7675d08845d2c64be014 as amended by Fallen Guardians 9e9f1733f998db82d535e540507bf6b268315232; all individual records preserved.
| Owner | Advantage | Trainer | Ace Trainer | Pro Trainer |
|---|---|---|---|---|
| Spiritomb | Cursed Souls: successful status move 1/16 max HP end-turn penalty once per Pokémon per turn | yes | yes | yes |
| Roserade | Garden of Thorns: special attack eligible three-turn binding, 1/16 residual, no refresh | no | no | yes |
| Togekiss | Heavenly Blessing revised: non-super-effective direct damage 0.8x | no | no | yes |
| Lucario | Aura Mastery: positive defensive stage bypass, +1 Speed per successful super-effective damaging move | no | yes | yes |
| Mega Milotic | Sacred Sanctuary: passive 1/16 max HP end-turn recovery | yes | yes | yes |
| Garchomp | Relentless Assault: eligible direct damage 1.3x versus target at/below half HP pre-hit | no | yes | yes |
All symmetric, independent protected timers; one-time first deployment except Milotic successful Mega Evolution. Immediate termination on associated Cynthia member fainting or independent timer expiry, whichever first. Switching neither removes nor refreshes; no reactivation. Preserve earned stages and ordinary remaining binds, immunities, legal escape, healing restrictions, ordinary weather/terrain and exact individual event contracts. Original Heavenly Blessing superseded. Exact field duration table remains unverified.

## Adaptive AI
Trainer: ordinary intelligent matchup and adaptive switching. Ace Trainer: advanced disruption, hazards, setup, coverage and priority, recovery and finishing pressure. Pro Trainer: expert adaptive AI weighs preserving still-active advantage owners via legitimate switching, super-effective Speed gains, special-attack trapping, low-HP finishing, useful recovery without endless stalling, Garchomp sweeping opportunities. No forced order after lead, hidden stat bonuses, advance player-action reading, immunity bypass or special AI privileges. These are design goals, not proven native AI behavior.

## QA and integration gates
Validate all 18 sets and shared cap, levels, legal moves, effective categories and flags, item/ability/form routing, imported fangs, Roserade hazards and Mega Milotic access, Mega transition, native UI, ability toggle, suppression and legitimate AI. Exact EV/IV, field duration table, event ordering, binding ownership, save/recording migration, DS sprite/icon/palette and stone integration, full native build/emulator balance tests remain unresolved. Require all six individual field QA contracts and Fallen Guardians tests, including mid-action fainting, same-species identity, timer expiry, multi-hit and residual interactions. Preserve all prior art approvals; no inferred acceptance.

## Source records
Trainer d33a4340b6406082b29431c450c34b663b0acc21 synchronized by 62026f6d9a1a57d92cc66d863be6d0ad9633c002; Ace Trainer 7d3a89ea6c2e2dccddc7a54d2c249d0b7886e728. Pro Trainer approved in this record. No GitHub Actions, main changes, production IDs, purchases, runtime edits or playable ROM modifications.
