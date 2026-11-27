# Bertha — consolidated three-difficulty gameplay authority (2026-11-27)

Explicit user approval of Pro Trainer on 2026-11-27; this document consolidates the two previously committed teams without replacing their source records. Design only. Shared player level cap: 67. No native implementation or native QA completion implied.

## Trainer (lead Whiscash)
| Pokémon | Level | Nature | Held item | Selected primary | Moves |
|---|---:|---|---|---|---|
| Whiscash | 63 | Relaxed | Rindo Berry | Unaware | Earthquake; Waterfall; Ice Beam; Yawn |
| Donphan | 64 | Impish | Sitrus Berry | Sturdy | Earthquake; Ice Shard; Rapid Spin; Knock Off |
| Nidoqueen | 64 | Modest | Expert Belt | Sheer Force | Earth Power; Sludge Bomb; Flamethrower; Ice Beam |
| Gliscor | 65 | Jolly | Sharp Beak | Sand Veil | Earthquake; Aerial Ace; Ice Fang; Roost |
| Rhyperior | 66 | Adamant | Soft Sand | Solid Rock | Earthquake; Rock Blast; Megahorn; Thunder Punch |
| Hippowdon -> Mega Hippowdon | 67 | Impish | Hippowdonite | Quicksand (Mega only) | Earthquake; Stone Edge; Ice Fang; Slack Off |

Source: a3a0639e6396d194f8fd9d67f821f75c91ed85c8, docs/BERTHA_TRAINER_GAMEPLAY_AUTHORITY_2026-11-27.md. Preserve original design; exact Trainer AI parameters pending.

## Ace Trainer (lead Donphan)
| Pokémon | Level | Nature | Held item | Selected primary | Moves |
|---|---:|---|---|---|---|
| Donphan | 65 | Impish | Smooth Rock | Sturdy | Earthquake; Stealth Rock; Rapid Spin; Sandstorm |
| Whiscash | 65 | Relaxed | Leftovers | Unaware | Earthquake; Waterfall; Yawn; Protect |
| Nidoqueen | 66 | Modest | Life Orb | Sheer Force | Earth Power; Sludge Bomb; Flamethrower; Ice Beam |
| Gliscor | 66 | Jolly | Rocky Helmet | Sand Veil | Earthquake; Aerial Ace; U-turn; Roost |
| Rhyperior | 67 | Adamant | Assault Vest | Solid Rock | Earthquake; Rock Blast; Megahorn; Thunder Punch |
| Hippowdon -> Mega Hippowdon | 67 | Impish | Hippowdonite | Quicksand (Mega only) | Earthquake; Stone Edge; Ice Fang; Slack Off |

Source: 04c8e09db18b50952fe1f9d9da680657a0d9ed50, docs/BERTHA_ACE_TRAINER_GAMEPLAY_AUTHORITY_2026-11-27.md. Tactical AI: appropriate weather/hazards, favorable switches and type weaknesses, Yawn/hazard synergy, avoid redundant weather/recovery, flexible Mega timing and deployment, legitimate battle information only. Smooth Rock extends ordinary sandstorm only.

## Pro Trainer (newly approved; lead Donphan)
| Pokémon | Level | Nature | Held item | Selected primary | Moves |
|---|---:|---|---|---|---|
| Donphan | 67 | Impish | Rocky Helmet | Sturdy | Earthquake; Stealth Rock; Rapid Spin; Knock Off |
| Whiscash | 67 | Careful | Leftovers | Unaware | Earthquake; Liquidation; Yawn; Protect |
| Nidoqueen | 67 | Modest | Life Orb | Sheer Force | Earth Power; Sludge Bomb; Flamethrower; Thunderbolt |
| Gliscor | 67 | Jolly | Yache Berry | Sand Veil | Earthquake; Acrobatics; U-turn; Roost |
| Delta Flygon | 67 | Adamant | Assault Vest | Dust Wings | First Impression; Leech Life; Earthquake; Body Slam |
| Hippowdon -> Mega Hippowdon | 67 | Impish | Hippowdonite | Quicksand (Mega only) | Earthquake; Stone Edge; Ice Fang; Slack Off |

Approved adaptive AI: coordinate weather, hazards and forced switches; preserve Delta Flygon for appropriate sand restoration or first-turn First Impression; recognize favorable Mega timing; evaluate revealed moves/items/abilities; anticipate likely switches using legitimate information only, never read selected player action; preserve meaningful counterplay, no unavoidable defensive loop. Team order after lead is not a mandatory deployment order.

## Shared species and field safeguards
- Selected regular primaries and historical innates subject to reconciliation against latest authoritative DS species data, no species overrides. Donphan historical reference Stamina/Overcoat/Tough Claws; Nidoqueen Poison Touch/Filter/Unnerve. Other regular historical assignments remain unverified; preserve normal Hippowdon abilities.
- Mega Hippowdon Ground/Rock, 108/142/158/68/102/47 = 625 BST; Quicksand; Solid Rock/Sand Force/Stamina; Hippowdonite; historical Stage20 artwork. Preserve definitions and immunities.
- Delta Flygon Ground/Bug, 100/150/100/10/120/40 = 520 BST; Dust Wings; Dragonize/Sand Force/Sand Stream; approved four moves and Assault Vest unchanged. Desert Scarab authority 342ab4f90fa692549062ec34ddcdf4fb0616c86b. All three Delta artworks remain unapproved. No inferred approvals or art promotion.
- Shifting Sands and Erosion preserve prior mechanics, activation, independent durations and counterplay. Exact historical duration table unresolved; no invented values.
- Native QA gates: species ability reconciliation; move legality and inheritance; sand and home-field interactions and immunities; first-turn First Impression; Assault Vest; Yache consumption/Acrobatics; Life Orb/Sheer Force; fair AI and counterplay; artwork/resource acceptance separately. Exact EV/IV spreads remain pending.
- Preserve all historical commits, artwork statuses and decisions. No GitHub Actions, main changes, production IDs, runtime edits or playable ROM modifications. No Flint design decisions approved by this document.
