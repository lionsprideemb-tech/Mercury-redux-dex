# Flint — Mega Magmortar gameplay authority (2026-11-27)

Explicit user approval on 2026-11-27. Design authority only; no native implementation or completed QA implied.

## Species and battle set
- Flint's signature Mega Magmortar remains Fire/Steel.
- Primary: Incendiary Artillery.
- Innates: Mega Launcher, Flash Fire, Thermal Overload.
- This supersedes the historical Mega-only primary/innate package Mega Launcher / Flame Body / Flash Fire / Bulletproof. Preserve regular Magmortar's existing species data and abilities.
- Flint's approved moves: Flame Burst, Flash Cannon, Plasma Pulse, Scatter Blast. Authorize intended access for this Mega subject to exact learnset route reconciliation and native QA; do not silently alter unrelated species learnsets.
- Preserve historical stats and Mega Stone route pending final reconciliation. Older conversation-recovered candidate 75/105/82/165/105/108 (640 BST) and Magmortarite are historical references, not independently verified latest production authority. Batch025 corroborates Attack 105 and Special Attack 165; Stage23 explicitly leaves full stat row and final stone/route unresolved. No production IDs assigned. Nature, level, and EV/IV spread not newly approved here.
- Stage21 graphics package remains historical technical candidate with final owner visual approval pending; no artwork promotion.

## Incendiary Artillery
All damaging attacks classified as launcher moves have a 30% chance to inflict burn on eligible targets, and deal 1.5x damage against targets already burned before damage. Use shared effective launcher classification, including approved imported/future moves; no automatic classification by name. Preserve native secondary effects, resolve before extra burn attempt; for existing natural burn chance use the higher of the native chance or 30%, not independent stacked rolls. Once per successful move per target, not per hit. Preserve burn immunity (including Fire typing and applicable abilities), existing major status, Substitute protection and ordinary prevention rules. Newly inflicted burn does not retroactively boost triggering damage. No bypass of Protect, type/ability immunities or missed attacks.

## Thermal Overload
Mega Magmortar superheats internal flames into plasma; metallic cannons require cooling. A successful Electric-type damaging launcher attack requires one standard recharge turn, including a successful knockout. No recharge on missed, blocked or immune attack. Non-Electric launcher moves unaffected. Use effective move type and launcher classification; integrate with native Hyper Beam-style recharge rather than duplicate or extend an existing recharge. Verify global innate toggle, ability suppression and lifecycle behavior: if innates disabled, both Mega Launcher bonus and Thermal Overload drawback are disabled; Incendiary Artillery remains subject to ordinary primary ability routing. Exact edge cases require native QA. No global changes to Electric moves or other species.

## Move preservation and QA
- Mega Launcher retains historical Mercury 1.3x launcher multiplier and existing Heal Pulse semantics; no global ability rewrite. Flash Fire unchanged.
- Plasma Pulse source: Electric/Special, 65 BP, 100 accuracy, 10 PP, normal priority, single target, no contact, launcher; double damage against qualifying status and 10% paralysis chance. Preserve full synergy (2x status, 1.3x Mega Launcher, 1.5x already burned-target bonus, nominal 3.9x before other modifiers). Native secondary effect precedence, status eligibility and integer damage routing require QA. No additional nerf authorized.
- Scatter Blast source: Ground/Special, 65 BP, 100 accuracy, 5 PP, normal priority, single target, no contact, launcher; damaging hit establishes Stealth Rock. Preserve exact source mechanics.
- Source: Pokemon-moves pinned commit 4250c4bfbb2e8dddd117160cec9e1e8395dfe9f7, manifests/community_moves.csv (blob 37c6d2f9cd6bf22865c424a642f45a545605e2db) and manifests/FULL_MOVE_APPROVAL_DETAILS.csv. Historical Flame Burst and Flash Cannon launcher evidence is not final DS flag proof.
- All four native move flags, exact powers, availability, species-specific access, effect handlers, animation resources and actual combined runtime remain unverified. DS checkpoint 51463d08cca1f47e804761fd235898b7e8c7b0e4 documents unresolved combined source reconstruction. Test recharge including KO, immunity, miss, Protect, Substitute, multi-target/multi-hit, existing recharge, innate OFF, suppression, switching and AI; test native secondary effects, burn timing and immunity, hazard placement, damage stacking and counterplay. No claim of native implementation.

## Preservation
Preserve Bertha consolidated commit 9d1b071f107f3e9d692f5e7aeaa2d76b57d350ef and all prior historical decisions. No GitHub Actions, main changes, runtime edits, production IDs, art changes or playable ROM modifications. Flint protected home-field advantages and difficulty teams remain separate unapproved review items.
