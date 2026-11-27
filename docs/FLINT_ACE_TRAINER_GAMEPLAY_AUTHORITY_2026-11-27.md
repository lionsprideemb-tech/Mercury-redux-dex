# Flint — Ace Trainer difficulty gameplay authority (2026-11-27)

Explicit owner approval. Design authority only; native implementation and QA pending.

Shared player level cap: **69**, identical across Trainer, Ace Trainer and Pro Trainer. Pro Trainer remains separate unapproved review.

| Pokémon | Level | Nature | Held item | Selected primary | Moves |
|---|---:|---|---|---|---|
| Rapidash (lead) | 67 | Jolly | Life Orb | Reckless | Flare Blitz; High Horsepower; Megahorn; Wild Charge |
| Houndoom | 67 | Timid | Focus Sash | Intimidate | Flamethrower; Dark Pulse; Nasty Plot; Destiny Bond |
| Rotom-Heat | 68 | Bold | Leftovers | Levitate | Overheat; Volt Switch; Hex; Pain Split |
| Chandelure | 68 | Modest | Choice Specs | Infiltrator | Hex; Overheat; Energy Ball; Shadow Ball |
| Infernape | 69 | Jolly | Assault Vest | Iron Fist | Flare Blitz; Drain Punch; Mach Punch; U-turn |
| Magmortar -> Mega Magmortar | 69 | Modest | Magmortarite (historical name; final binding pending) | Incendiary Artillery (Mega only) | Flame Burst; Flash Cannon; Plasma Pulse; Scatter Blast |

Preserve historical species innates: Rapidash Flame Body/Hunter's Horn/Quick Feet; Houndoom Unnerve/Strong Jaw/Early Bird; Rotom-Heat Prankster/Infiltrator/Overcoat; Chandelure Cursed Body/Levitate/Competitive; Infernape Reckless/Quick Feet/Inner Focus. Historical Batch025 evidence carried forward from Trainer authority; reconcile exact current DS species data before implementation. Preserve regular Magmortar and approved Mega Launcher/Flash Fire/Thermal Overload Mega innates. No global species overrides.

Approved tactical AI: coordinate Volt Switch and U-turn for favorable matchups; prefer Hex against burned targets where appropriate; recognize appropriate Nasty Plot and Destiny Bond opportunities; consider delaying Mega Evolution while allied Levitate is strategically valuable; account for mandatory Plasma Pulse recharge before selecting it; use legitimate battle information, never read the player's selected action. Preserve meaningful counterplay and flexible deployment after lead.

Preserve Trainer commit 575d5c22b18754de34a35f59a6dd96669aa640d3; Mega Magmortar 4086f763661c52175cb6b4db31653e64ce611806; Molten Floor 51936a209efd0d32610468216bede5521b6e7a79; Thermal Turbulence 6e257a5696a57f8233a6bf06c66aec9395e08a37; Bertha consolidated 9d1b071f107f3e9d692f5e7aeaa2d76b57d350ef. No changes to approved field or Mega gameplay, full Plasma Pulse damage synergy, recharge or historical artwork statuses.

Native QA gates: historical and current learnset compatibility, all ability and move effects, item binding, final Mega stats, screen and immunity routing, independent field timers, AI switching/choice lock/Assault Vest/Focus Sash/Destiny Bond, mandatory recharge, balanced counterplay. Exact EV/IV spreads, historical durations, Molten Floor initial-deployment behavior and Stage21 art approval remain unresolved. No production IDs, native implementation, artwork changes, GitHub Actions, main changes or playable ROM modifications.
