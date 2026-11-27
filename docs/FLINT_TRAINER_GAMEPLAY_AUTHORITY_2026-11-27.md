# Flint — Trainer difficulty gameplay authority (2026-11-27)

Explicit owner approval. Design authority only; native implementation and QA pending.

Shared player level cap: **69**, identical across Trainer, Ace Trainer and Pro Trainer. The latter two rosters remain separate unapproved review items.

## Trainer roster
| Pokémon | Level | Nature | Item | Selected primary | Moves |
|---|---:|---|---|---|---|
| Rapidash (lead) | 65 | Jolly | Charcoal | Reckless | Flare Blitz; High Horsepower; Megahorn; Quick Attack |
| Houndoom | 66 | Modest | Black Glasses | Intimidate | Flamethrower; Dark Pulse; Sludge Bomb; Nasty Plot |
| Rotom-Heat | 66 | Bold | Sitrus Berry | Levitate | Overheat; Thunderbolt; Hex; Will-O-Wisp |
| Chandelure | 67 | Modest | Spell Tag | Infiltrator | Shadow Ball; Hex; Overheat; Pain Split |
| Infernape | 68 | Jolly | Expert Belt | Iron Fist | Fire Punch; Drain Punch; Mach Punch; Thunder Punch |
| Magmortar -> Mega Magmortar | 69 | Modest | Magmortarite (historical name; final binding pending) | Incendiary Artillery (Mega only) | Flame Burst; Flash Cannon; Plasma Pulse; Scatter Blast |

Preserve historical species innates; Batch025 Stage3 historical source confirms Rapidash Flame Body/Hunter's Horn/Quick Feet; Houndoom Unnerve/Strong Jaw/Early Bird; Rotom-Heat Prankster/Infiltrator/Overcoat; Chandelure Cursed Body/Levitate/Competitive; Infernape Reckless/Quick Feet/Inner Focus. Preserve regular Magmortar's existing abilities and Mega Magmortar's approved Mega Launcher/Flash Fire/Thermal Overload innates. These are selected trainer primaries, not global species modifications. Verify latest DS reconciliation before implementation.

Preserve approved Mega Magmortar Fire/Steel gameplay authority 4086f763661c52175cb6b4db31653e64ce611806; Molten Floor 51936a209efd0d32610468216bede5521b6e7a79; Thermal Turbulence 6e257a5696a57f8233a6bf06c66aec9395e08a37; Bertha consolidated 9d1b071f107f3e9d692f5e7aeaa2d76b57d350ef and all previous decisions. No changes to existing field mechanics or artwork statuses.

Team intent: Rapidash physical lead, Houndoom Intimidate and special offense, Rotom-Heat Water coverage, Chandelure burn exploitation, Infernape Rock coverage and priority, Mega Magmortar artillery finisher. Levitate is bypassed by Thermal Turbulence without grounding affected Pokémon. Do not infer forced deployment sequence after lead. No new exact AI specification or EV/IV spread approved.

Implementation gates: historical move legality and species abilities, item binding, exact final Mega stats, launcher flag routing, full custom move mechanics, Thermal Overload mandatory recharge and full Plasma Pulse synergy, field activation/timers and counterplay, native QA. Exact historical duration values and Molten Floor initial-deployment burn remain unresolved. Preserve Stage21 art candidate status. No production IDs, runtime changes, artwork changes, GitHub Actions, main changes or playable ROM modifications.
