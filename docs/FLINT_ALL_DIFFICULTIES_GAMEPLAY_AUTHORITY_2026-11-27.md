# Flint — consolidated all-difficulty gameplay authority (2026-11-27)

Explicit owner approval of Pro Trainer and consolidation of prior approved Trainer and Ace Trainer. Design authority only; native implementation and QA pending. Shared player level cap **69** across all three difficulties. Earlier approval documents remain intact.

## Trainer (preserved verbatim roster)
| Pokémon | Level | Nature | Item | Selected primary | Moves |
|---|---:|---|---|---|---|
| Rapidash (lead) | 65 | Jolly | Charcoal | Reckless | Flare Blitz; High Horsepower; Megahorn; Quick Attack |
| Houndoom | 66 | Modest | Black Glasses | Intimidate | Flamethrower; Dark Pulse; Sludge Bomb; Nasty Plot |
| Rotom-Heat | 66 | Bold | Sitrus Berry | Levitate | Overheat; Thunderbolt; Hex; Will-O-Wisp |
| Chandelure | 67 | Modest | Spell Tag | Infiltrator | Shadow Ball; Hex; Overheat; Pain Split |
| Infernape | 68 | Jolly | Expert Belt | Iron Fist | Fire Punch; Drain Punch; Mach Punch; Thunder Punch |
| Magmortar -> Mega Magmortar | 69 | Modest | Magmortarite (historical name; final binding pending) | Incendiary Artillery (Mega only) | Flame Burst; Flash Cannon; Plasma Pulse; Scatter Blast |

## Ace Trainer (preserved verbatim roster)
| Pokémon | Level | Nature | Held item | Selected primary | Moves |
|---|---:|---|---|---|---|
| Rapidash (lead) | 67 | Jolly | Life Orb | Reckless | Flare Blitz; High Horsepower; Megahorn; Wild Charge |
| Houndoom | 67 | Timid | Focus Sash | Intimidate | Flamethrower; Dark Pulse; Nasty Plot; Destiny Bond |
| Rotom-Heat | 68 | Bold | Leftovers | Levitate | Overheat; Volt Switch; Hex; Pain Split |
| Chandelure | 68 | Modest | Choice Specs | Infiltrator | Hex; Overheat; Energy Ball; Shadow Ball |
| Infernape | 69 | Jolly | Assault Vest | Iron Fist | Flare Blitz; Drain Punch; Mach Punch; U-turn |
| Magmortar -> Mega Magmortar | 69 | Modest | Magmortarite (historical name; final binding pending) | Incendiary Artillery (Mega only) | Flame Burst; Flash Cannon; Plasma Pulse; Scatter Blast |

## Pro Trainer (newly approved)
| Pokémon | Level | Nature | Held item | Selected primary | Moves |
|---|---:|---|---|---|---|
| Tortemple (lead) | 69 | Relaxed | Heat Rock | Drought | Lava Plume; Earthquake; Rapid Spin; Yawn |
| Houndoom | 69 | Timid | Life Orb | Solar Power | Flamethrower; Dark Pulse; Solar Beam; Nasty Plot |
| Rotom-Heat | 69 | Bold | Air Balloon | Levitate | Overheat; Volt Switch; Hex; Pain Split |
| Gyarevelry | 69 | Modest | Throat Spray | Festivities | Fiery Dance; Clanging Scales; Alluring Voice; Moonlight |
| Infernape | 69 | Jolly | Assault Vest | Iron Fist | Flare Blitz; Drain Punch; Mach Punch; Thunder Punch |
| Magmortar -> Mega Magmortar | 69 | Modest | Magmortarite (historical name; final binding pending) | Incendiary Artillery (Mega only) | Flame Burst; Flash Cannon; Plasma Pulse; Scatter Blast |

## Innates and species authority
Rapidash Flame Body/Hunter's Horn/Quick Feet; Houndoom Unnerve/Strong Jaw/Early Bird; Rotom-Heat Prankster/Infiltrator/Overcoat; Chandelure Cursed Body/Levitate/Competitive; Infernape Reckless/Quick Feet/Inner Focus; Tortemple Flame Body/Solid Rock/Stamina; Gyarevelry Fey Flight/Two Step/Dancer; Mega Magmortar Mega Launcher/Flash Fire/Thermal Overload. Preserve regular Magmortar's existing abilities. Trainer primary selections are not global species changes. Tortemple historical 550 BST Fire typing and accepted art remain unchanged; conflicting historical level 32 vs 45 evolution records require reconciliation, no new evolution approval.

## Adaptive AI
Trainer roles and Ace tactical AI preserved exactly as their source approvals (below). Pro: The Furnace: Tortemple leads, establishes sunlight, uses Yawn to encourage switching into Molten Floor; The Wildfire: Houndoom, Rotom and Infernape exploit weakened opponents; The Fire Festival: Gyarevelry uses music/dance mechanics and preferably enters after Molten Floor expiry when tactically appropriate; The Artillery: Mega Magmortar activates Thermal Turbulence and applies approved artillery pressure. Strategic phases are not a mandatory deployment sequence. Use legitimate battle information, never read the player's selected action. Preserve field counterplay, terrain/weather rules, conditional timing and mandatory Plasma Pulse recharge. Misty Terrain does not cure existing burns but can prevent new status on grounded eligible targets. Air Balloon retains independent immunity under Thermal Turbulence; standard Rotom-Heat type effectiveness when Levitate bypassed and balloon absent is 4x, historical 2x example is erroneous, no change to approved mechanics. EV/IV spreads not yet approved.

## Preserved authority
Trainer 575d5c22b18754de34a35f59a6dd96669aa640d3; Ace Trainer 17c2e823e0e54202d907014743fdae6fb22d7156; Mega Magmortar 4086f763661c52175cb6b4db31653e64ce611806; Molten Floor 51936a209efd0d32610468216bede5521b6e7a79; Thermal Turbulence 6e257a5696a57f8233a6bf06c66aec9395e08a37; Gyarevelry 3c4d2753ae510ad7b58a3a97252c18e14b026a5d; Merrykarp a4a8c380f49a08ea8f7fee2ce264191f08c87e62; Bertha 9d1b071f107f3e9d692f5e7aeaa2d76b57d350ef. Preserve all original gameplay mechanics, including family-exclusive Festivities recovery, full Plasma Pulse synergy, both independent protected field timers and standard counterplay.

Native QA required: species/move/ability/item binding, custom move effects and launcher flags, Throat Spray/Dancer/Two Step nonrecursive routing, Misty Terrain and field timing, AI switching, immunities, screen mechanics, recharge, exact final Mega stats and stone binding, native archive acceptance and difficulty balancing. Exact field durations and initial deployment burn remain unresolved. Historical artwork linkage verified for Tortemple and Merrykarp, Gyarevelry remains HOLD_ACCEPTED_ART_UNLINKED; preserve Stage21 Mega Magmortar artwork status. No artwork changes, production IDs, native implementation, GitHub Actions, main changes or playable ROM modifications. Lucian remains separate design review.
