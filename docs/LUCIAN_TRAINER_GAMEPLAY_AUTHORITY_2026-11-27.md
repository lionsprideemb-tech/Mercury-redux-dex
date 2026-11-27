# Lucian — Trainer difficulty gameplay authority (2026-11-27)

Explicit owner approval. Design authority only; native implementation and QA pending. Shared player level cap **71**, identical across Trainer, Ace Trainer and Pro Trainer. Ace and Pro rosters remain separate review items.

| Pokémon | Level | Nature | Held item | Selected primary | Moves |
|---|---:|---|---|---|---|
| Mr. Mime (lead) | 67 | Timid | Light Clay | Filter | Psychic; Dazzling Gleam; Reflect; Light Screen |
| Espeon | 68 | Timid | Expert Belt | Magic Bounce | Psychic; Shadow Ball; Dazzling Gleam; Morning Sun |
| Slowking | 68 | Calm | Leftovers | Regenerator | Surf; Psychic; Flamethrower; Slack Off |
| Alakazam | 69 | Timid | Twisted Spoon | Magic Guard | Psychic; Focus Blast; Shadow Ball; Calm Mind |
| Gallade | 70 | Adamant | Scope Lens | Sharpness | Psycho Cut; Sacred Sword; Night Slash; Leaf Blade |
| Bronzong -> Mega Bronzong | 71 | Quiet | Bronzongite (historical name, final binding pending) | Resonant Bell (Mega only) | Psychic Noise; Expanding Force; Gyro Ball; Trick Room |

Preserve historical species innates from Batch025 Stage3: Mr. Mime Screen Cleaner/Friend Guard/Synchronize; Espeon Forewarn/Own Tempo/Inner Focus; Slowking Own Tempo/Natural Cure/Forewarn; Alakazam Forewarn/Telepathy/Psychic Surge; Gallade Inner Focus/Technician/Scrappy. Mega Bronzong Levitate/Heatproof/Analytic from approved Mega authority; regular Bronzong unchanged. Trainer primary selections do not modify global species abilities.

Team roles: Mr. Mime establishes screens; Espeon fast offense and Magic Bounce; Slowking special defensive pivot; Alakazam fast special offense and ordinary Psychic Terrain; Gallade physical wallbreaker; Mega Bronzong slow mixed fortress and tactical Trick Room. Preserve ordinary grounding requirements: Levitate normally prevents the user benefiting from grounded Psychic Terrain effects, including Expanding Force enhancement. No forced deployment order after lead, no automatic Trick Room or protected Psychic Terrain. Exact EV/IV and further AI tuning remain pending.

Preserve Premonition 96b3d6c46c8bc51169f0740d48cd6ad027458216, Dimensional Collapse a3050bee1d8332c1b93bca73115e1e0f0a517f7a, Mega Bronzong afdaf71951fbaffcd96c6031a6a9218115c4ecba, Flint consolidated def2c4483463789cacf47dd7a637584bf8db2b29 and all prior artwork and species decisions. Preserve approved Stage11R1 art, Bronzongite historical name, regular Bronzong, Resonant Bell and independent field mechanics.

Native QA gates: historical species/learnset and item compatibility, Mr. Mime Screen Cleaner and screen timing, Friend Guard singles scope, Magic Bounce, Regenerator/Natural Cure switching, Psychic Surge and grounded terrain checks, slicing flags and Sharpness/Technician interactions, Focus Blast accuracy, all Mega mechanics, independent protected fields and timers, legitimate AI information and counterplay. Exact protected durations, Mega Stone binding, dedicated icon, animation and DS compatibility unresolved. No GitHub Actions, main changes, production IDs, native runtime edits, artwork changes or playable ROM modifications.
