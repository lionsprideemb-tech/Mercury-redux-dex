# Desert Scarab family — approved gameplay design (2026-11-27)

Authority: explicit user approval in Pokémon Mercury Redux Development HQ on 2026-11-27. Design only; native implementation and QA are not approved as completed. This document resolves the early-stage typing decisions left open in docs/FLYGON_ROUTE_2_ROSTER_HANDOFF_2026-11-09.md, without changing that historical record.

| Species | Type | HP | Atk | Def | SpA | SpD | Spe | BST | Primary | Innate 1 | Innate 2 | Innate 3 |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|---|---|---|
| Delta Trapinch | Bug | 45 | 100 | 50 | 10 | 75 | 10 | 290 | Arena Trap | Strong Jaw | Sand Force | Overcoat |
| Delta Vibrava | Bug | 60 | 80 | 65 | 10 | 85 | 40 | 340 | Dust Wings | Dragonize | Sand Force | Overcoat |
| Delta Flygon | Ground/Bug | 100 | 150 | 100 | 10 | 120 | 40 | 520 | Dust Wings | Dragonize | Sand Force | Sand Stream |

- Delta Trapinch evolves into Delta Vibrava at level 35; Delta Vibrava evolves into Delta Flygon at level 45.
- Approved Trapinch learnset additions: Bug Bite, Bite, Crunch, Dig, Sand Tomb, First Impression.
- Approved Vibrava additions: U-turn, X-Scissor, Lunge, Body Slam, Leech Life; retain inherited Trapinch moves including First Impression.
- Exact move acquisition levels pending. No complete learnset replacement or changes to existing ability definitions authorized. Preserve the previously approved Delta Flygon learnset and gameplay without attempting to reconstruct unverified details.
- Bertha's approved Delta Flygon set: First Impression, Leech Life, Earthquake, Body Slam; Assault Vest. Preserve Shifting Sands and Erosion without redefining either. Prior Flygon gameplay details are recovered from the conversation; earlier gameplay commit not independently located.
- All three Delta artwork candidates remain unapproved. No production IDs, artwork promotion, regular Flygon family changes, historical vote changes, or Delta Mega. Preserve the regular single Mega Flygon plan and prior exclusions.
- Native QA required for evolution routing, ability interactions and innate routing, legal move availability and inheritance, item compatibility, artwork/resource acceptance separately, and regression checks.
- No GitHub Actions, main changes, runtime code, or playable ROM modifications. Bertha's remaining team compositions, levels, cap, and AI are separate design review items; no inferred approvals.
