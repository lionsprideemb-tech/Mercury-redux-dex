# Bertha — Ace Trainer difficulty gameplay authority (2026-11-27)

Authority: explicit user approval in Pokémon Mercury Redux Development HQ on 2026-11-27. Design only; native implementation and QA remain outstanding.

Shared player level cap: 67 for Trainer, Ace Trainer and Pro Trainer.

| Pokémon | Level | Nature | Held item | Selected primary (subject to historical species reconciliation) | Moves |
|---|---:|---|---|---|---|
| Donphan (lead) | 65 | Impish | Smooth Rock | Sturdy | Earthquake; Stealth Rock; Rapid Spin; Sandstorm |
| Whiscash | 65 | Relaxed | Leftovers | Unaware | Earthquake; Waterfall; Yawn; Protect |
| Nidoqueen | 66 | Modest | Life Orb | Sheer Force | Earth Power; Sludge Bomb; Flamethrower; Ice Beam |
| Gliscor | 66 | Jolly | Rocky Helmet | Sand Veil | Earthquake; Aerial Ace; U-turn; Roost |
| Rhyperior | 67 | Adamant | Assault Vest | Solid Rock | Earthquake; Rock Blast; Megahorn; Thunder Punch |
| Hippowdon -> Mega Hippowdon | 67 | Impish | Hippowdonite | Quicksand (Mega only) | Earthquake; Stone Edge; Ice Fang; Slack Off |

Preserve all historical species abilities and innates, with no species-row edits. Donphan's historical reference is Stamina, Overcoat, Tough Claws; Nidoqueen's is Poison Touch, Filter, Unnerve. Reconcile all regular species assignments against latest authoritative DS data before implementation. Preserve normal Hippowdon abilities. Mega Hippowdon retains Ground/Rock, 108/142/158/68/102/47 (625 BST), Quicksand, Solid Rock, Sand Force, Stamina, Hippowdonite and Stage20 artwork.

## Approved tactical AI
- Prioritize sandstorm and Stealth Rock when appropriate.
- Recognize favorable switches and opposing type weaknesses; coordinate Yawn with entry hazards.
- Avoid redundant weather setup and unnecessary recovery.
- Preserve Mega Hippowdon for favorable matchups without requiring it to be the last Pokémon.
- Only use legitimately available battle information; never read the player's selected action before deciding its own.
- Smooth Rock extends ordinary sandstorm duration only; no alteration of protected home-field timers.

## Preservation and QA
Preserve Trainer commit a3a0639e6396d194f8fd9d67f821f75c91ed85c8 and Desert Scarab authority commit 342ab4f90fa692549062ec34ddcdf4fb0616c86b. Keep Delta Flygon's approved stats, abilities and Bertha moveset/item; no Delta artwork approved or promoted. Shifting Sands and Erosion remain protected with existing mechanics, activation, independent durations and counterplay; exact historical numerical durations unresolved. Do not substitute inferred values. Preserve all historical species and art decisions.

Native QA required for all selected primaries, move legality, innate routing, Life Orb/Sheer Force, weather duration, Rock-type sandstorm special defense, Assault Vest restrictions, switching AI and field counterplay. Exact EV/IV spreads remain pending. No runtime edits, main changes, playable ROM modifications, production IDs, or GitHub Actions. Pro Trainer is not approved by this document.
