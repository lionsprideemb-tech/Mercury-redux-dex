# Lucian — Ace Trainer gameplay authority (2026-11-27)

Explicit owner approval. Design authority only; native implementation and QA pending. Shared player level cap **71**, identical across Trainer, Ace Trainer and Pro Trainer. Pro Trainer remains a separate review item.

| Pokémon | Level | Nature | Held item | Selected primary | Moves |
|---|---:|---|---|---|---|
| Mr. Mime (lead) | 69 | Timid | Light Clay | Filter | Dazzling Gleam; Encore; Reflect; Light Screen |
| Espeon | 69 | Timid | Life Orb | Magic Bounce | Psychic; Aura Sphere; Shadow Ball; Morning Sun |
| Slowking | 70 | Relaxed | Leftovers | Regenerator | Surf; Future Sight; Flamethrower; Slack Off |
| Alakazam | 70 | Timid | Focus Sash | Magic Guard | Expanding Force; Focus Blast; Shadow Ball; Calm Mind |
| Gallade | 71 | Adamant | Expert Belt | Sharpness | Psycho Cut; Sacred Sword; Night Slash; Swords Dance |
| Bronzong -> Mega Bronzong | 71 | Quiet | Bronzongite (historical name, final binding pending) | Resonant Bell (Mega only) | Psychic Noise; Expanding Force; Gyro Ball; Trick Room |

Preserve historical innates: Mr. Mime Screen Cleaner/Friend Guard/Synchronize; Espeon Forewarn/Own Tempo/Inner Focus; Slowking Own Tempo/Natural Cure/Forewarn; Alakazam Forewarn/Telepathy/Psychic Surge; Gallade Inner Focus/Technician/Scrappy; Mega Bronzong Levitate/Heatproof/Analytic. Regular Bronzong unchanged. Trainer-selected primaries do not modify global species mechanics.

Approved tactical AI: Mr. Mime leads, establishes screens and uses Encore against appropriate previously observed moves; Slowking uses Future Sight and pivots to favorable matchups, including Gallade; Gallade exploits screens and delayed attacks with physical offense and appropriate setup; Espeon and Alakazam supply special pressure, Alakazam uses its ordinary Psychic Terrain from Psychic Surge while innates active. Mega Bronzong activates Dimensional Collapse and chooses Trick Room when advantageous; avoid activating Trick Room while faster allied attackers retain favorable matchups. No mandatory deployment sequence after lead; use only legitimate battle information, never read player-selected actions. Preserve normal grounded terrain rules, including Mega Bronzong's Levitate interaction. No automatic Trick Room or protected terrain implied.

Preserve Trainer commit e20ec6ba1e5577700cfc98b910e4e588291abbe8, Premonition 96b3d6c46c8bc51169f0740d48cd6ad027458216, Dimensional Collapse a3050bee1d8332c1b93bca73115e1e0f0a517f7a, Mega Bronzong afdaf71951fbaffcd96c6031a6a9218115c4ecba, Flint consolidated def2c4483463789cacf47dd7a637584bf8db2b29 and all prior species/artwork decisions. No changes to approved mechanics. Espeon Aura Sphere supported by historical Batch004 level-up data; other new move access and exact DS parameters require reconciliation.

Native QA gates: all moves, abilities, item and form bindings; Encore, screens and Screen Cleaner, Future Sight delayed damage and type/field timing, Regenerator/Natural Cure pivoting, Psychic Surge and Expanding Force grounding, Magic Guard/Focus Sash, Sharpness flags, Resonant Bell sound rules, Analytic and Trick Room, independent protected fields, AI and counterplay. Exact EV/IV, field durations, Mega stone binding, icon and DS graphics acceptance remain pending. No GitHub Actions, main changes, production IDs, artwork changes, native runtime edits or playable ROM modifications.
