# Cynthia — Mega Milotic approved gameplay authority (2026-11-27)

Explicit owner approval. Design authority only; native implementation and QA pending.

## Species and Champion identity
- Water/Fairy, 640 BST: HP 95, Attack 60, Defense 109, Special Attack 135, Special Defense 155, Speed 86. Preserve recovered September 15 R8 design record R0517; do not substitute R0518 Elite Redux donor stats.
- Cynthia's Champion Mega. Garchomp remains her highest-level signature ace in all three difficulty tiers. Exact levels, cap, teams, field effects and AI remain separate design review.
- Miloticite historical stone name; verify final symbolic item/form route (REV6 ITEM_MILOTICITE; R8 text also uses Milotite). No new production IDs.
- Divine Elegance is the exclusive Mega primary, replacing historical Multiscale. Innates remain Marvel Scale, Competitive, Serene Grace. Do not add Multiscale as an extra innate or change regular Milotic. Historical source differences for regular Milotic are not resolved by this approval.

## Divine Elegance
- Successful damaging Water- or Fairy-type moves restore HP equal to 25% of actual HP damage inflicted; effective move type governs eligibility. No bonus for theoretical overkill, failed/missed/protected/immune attacks or damage not actually inflicted on target HP. No direct damage modifier. Preserve original move effects and normal recovery restrictions.
- Direct HP-restoring moves gain 1.3x their normal healing amount (e.g. ordinary half-max-HP Recover becomes 65% before rounding/caps). Preserve move-specific recovery conditions and missing-HP caps. Exclude passive recovery, held items and Divine Elegance's own damage-based recovery from the multiplier. Do not recursively trigger recovery; no additional healing source on a failed recovery event.
- Ordinary healing prevention, Psychic Noise, Heal Block and bleeding remain applicable; preserve standard immunity, protection and counterplay. Native drain interactions, multi-hit/multi-target aggregation and rounding, Substitute, Liquid Ooze and ability suppression require QA; do not imply new global rules or an immunity override. Native effects and actual damage accounting must not be double counted.
- No field advantage is implicitly activated by this signature. Preserve ordinary innate toggle and applicable suppression.

## Cynthia battle set
Bold nature; Miloticite; Scald / Moonblast / Calm Mind / Recover. Final level pending Champion roster review. Scald and Moonblast ordinary secondary effects benefit from Serene Grace under existing rules, not hard-coded new rates. Recover confirmed in R8 inherited Mercury level-up data at level 28. Scald appears in distinct donor row R0518; exact final Mercury access and parameters for all four require native reconciliation. No unapproved learnset overhaul.

## Historical recovery and preservation
Mercury-redux-dex data/pokedex/completion_overlay_r8.json.gz.b64 blob e68f6dedd897406f3368d17c17241335a966d11a and design_completion_118.json.gz.b64 blob a8647c5b01d5296e2904df1206865db6d4ce7b32: R0517 completed design 95/60/109/135/155/86, 640, Multiscale and Marvel Scale/Competitive/Serene Grace, inherited Mercury level-up list. Earlier review_overlay_r7.json.gz.b64 blob 352966614352863a7f48c75fa32147ff6c4f5bc8 records 60 Attack/135 Sp. Atk recovered and other stats R7 proposal; R8 completion carried those into owner-authorized design package. This approval explicitly preserves the complete spread. Separate R0518 donor 95/69/110/129/156/81 is not Cynthia's authority.
Stage23 Mega master and Stage4 2026-09-12 graphics validation preserve Cynthia's owner-approved artwork; historical front/back bindings gMonFrontPic_MercuryER12_R0518_MiloticMega and gMonBackPic_MercuryER12_R0518_MiloticMega, indexed 64x128 animation and 64x64 back, normal/shiny 16-entry palettes; Stage4 shared 22/22 checks not full native compile. R8 sprite_completion_r8.json.gz.b64 blob 0cd36a0160fae30f78b0efa05130b65f1d1efb6c exact staged GBA atlas identity R0517. Preserve exact artwork; no replacement, new approval or DS acceptance inferred. Dedicated icon and native binding unresolved.
Preserve historical Cynthia roster Spiritomb/Roserade/Togekiss/Lucario/Mega Milotic/Garchomp, Lucian consolidated d8c7d80a3cbd7eca84e8b4de584c25b988239e88 and all prior approved species, fields, artwork and decisions. No Champion fields approved here.

## Native QA gates
Effective type, actual target HP delta and overkill, immune/missed/protected hits, substitute and multi-target/multi-hit accounting, drain ordering and applicable restrictions, Heal Block/Psychic Noise/bleeding, missing-HP cap and rounding, direct move vs passive/item/ability recovery and recursion prevention, status and Marvel Scale, Competitive, Serene Grace, global innate toggle and ability suppression, Mega transition/stone, exact move access and effects, legitimate adaptive AI and ordinary counterplay. Native combined runtime reconstruction, DS graphics/icon and form/stone acceptance pending. No GitHub Actions, main changes, production IDs, purchases, runtime edits, artwork changes or playable ROM modifications.
