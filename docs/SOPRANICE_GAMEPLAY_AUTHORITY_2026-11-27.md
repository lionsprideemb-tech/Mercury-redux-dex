# Sopranice — approved gameplay authority (2026-11-27)

Explicit owner approval. Design authority only; native implementation and QA pending.

## Species
- Ice/Psychic, 550 BST: HP 75, Attack 50, Defense 75, Special Attack 135, Special Defense 125, Speed 90. This explicitly approved reconciliation supersedes incomplete historical stat records; not a claim of exact donor parity.
- Jynx evolves at level 45, normal evolution. No Mega Sopranice or Cryonessa. Preserve Smoochum/Jynx mechanics and existing family art.
- Selectable primaries: Snow Song, Psychic Surge, Reverberate (historical constant ABILITY_REVERBATE; verify final symbolic binding). Replaces Dry Skin in Sopranice only.
- Innates: Amplifier, Resonance, Beautiful Music. Supersedes Sopranice's historical Forewarn/Competitive/Ice Body only; do not alter global ability mechanics or other species.

## Snow Song
Retain name and original behavior: Normal-type sound moves become Ice-type; damaging sound moves receive 1.2x power. Add 20% chance of Frostbite on successful damaging sound moves. Use effective sound/type classification and ordinary eligibility, no guaranteed damage or immunity bypass. Preserve non-Normal sound move types and native effects. No additional power for status moves. New Frostbite chance is not retroactive to damage.

## Musical innates and interaction contract
- Amplifier: historical 1.3x damaging sound move power and eligible all-opposing-target sound routing.
- Resonance: historical 30% chance of bleeding from successful damaging sound attacks.
- Beautiful Music: historical 50% infatuation chance regardless of gender; preserve other ordinary eligibility/immunity rules.
- Reverberate classifies Normal-type moves as sound; preserve move category and ordinary targeting exceptions. Alternate primary, not simultaneously active with Snow Song under ordinary selection.
- For the approved damaging set, each eligible additional status roll at most once per successful damaging sound move per target, not per hit; preserve independent eligible rolls, original move effects, Soundproof, Substitute sound rules, protection, type/ability immunities and status eligibility. Native status effects resolve normally, no forced overwrite of existing status, no recursive generated attack or double application. Do not change global Beautiful Music status-move behavior merely from this species-specific damaging-set contract.
- Intended illustrative multiplicative sound power interaction 1.2 x 1.3 = 1.56 before STAB/other modifiers; verify actual native rounding, ordering and stacking, including innate toggle, suppression and type conversion. Do not add damage multipliers beyond approved effects.

## Lucian battle set
Level 71, Timid, Throat Spray, Snow Song primary; Hyper Voice / Psychic Noise / Alluring Voice / Sparkling Aria. All four are proposed donor-derived access now approved for Lucian design, subject to native learnset reconciliation. Preserve Soundproof as counterplay; no unapproved learnset overhaul.

## Historical evidence and QA
Batch025 historical Sopranice 50 Attack/135 Special Attack, Snow Song/Psychic Surge/Dry Skin, Forewarn/Competitive/Ice Body; REV6 R1028 KEEP and level 45 Jynx evolution. Sprites historical reconciliation ledger blob 61d36e9bdbadc762088a6be3a6aae6cd3401a094 R1028 exact accepted art sopranice|pixelsha256:c578d734ba88113861e321d45628a9c9390c1375f0d1fc2839e0ab9c09b1f3c5. Preserve approval, no invented artwork/native DS acceptance.
Historical DS Release8 checkpoint 51463d08cca1f47e804761fd235898b7e8c7b0e4 and installer blob c942a05660cc51954fd2a5717738c3b9f5656ca6 provide battle-context bleeding and Frostbite source evidence: bleeding 1/16 max HP residual, blocks healing and positive stat changes, Rock/Ghost immunity; Frostbite 1/8 max HP residual, halves special move power, Ice immunity; Magic Guard/Cosmic Dust residual exceptions in historical source. Preserve historical status behavior rather than redesigning global statuses. Source fragments do not prove complete native runtime, status persistence/cure routing or major-status exclusivity. Historical Resonance hook uses primary getter, requiring context-owned innate routing. QA all status eligibility, coexistence, healing/cure/switch behavior, residual and damage order, Soundproof, type changes, sound flags, all-target routing, Throat Spray, innate toggle, suppression, legitimate AI and independent field effects. Full original learnset, native status and art readiness unresolved.

Preserve Lucian Ace commit 1864972cb48c0ef6a88fcb0a39cf8e6139d6c574, Trainer e20ec6ba1e5577700cfc98b910e4e588291abbe8, Premonition 96b3d6c46c8bc51169f0740d48cd6ad027458216, Dimensional Collapse a3050bee1d8332c1b93bca73115e1e0f0a517f7a, Mega Bronzong afdaf71951fbaffcd96c6031a6a9218115c4ecba, shared cap 71 and all prior approvals. Wyrdeer and Sopranice selected Pro roster candidates; Wyrdeer historical species unchanged; final six-member team and AI remain separate review. No GitHub Actions, main changes, production IDs, native runtime edits, artwork changes or playable ROM modifications.
