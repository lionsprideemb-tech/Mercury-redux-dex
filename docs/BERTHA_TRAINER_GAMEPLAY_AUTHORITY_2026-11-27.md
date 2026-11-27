# Bertha — Trainer difficulty gameplay authority (2026-11-27)

Authority: explicit user approval in Pokémon Mercury Redux Development HQ on 2026-11-27. Design only; no native implementation, production IDs, or completed native QA implied.

## Approved Trainer roster
Shared player level cap: 67 across Trainer, Ace Trainer and Pro Trainer.

| Pokémon | Level | Nature | Held item | Selected primary (subject to species reconciliation) | Four moves |
|---|---:|---|---|---|---|
| Whiscash | 63 | Relaxed | Rindo Berry | Unaware | Earthquake; Waterfall; Ice Beam; Yawn |
| Donphan | 64 | Impish | Sitrus Berry | Sturdy | Earthquake; Ice Shard; Rapid Spin; Knock Off |
| Nidoqueen | 64 | Modest | Expert Belt | Sheer Force | Earth Power; Sludge Bomb; Flamethrower; Ice Beam |
| Gliscor | 65 | Jolly | Sharp Beak | Sand Veil | Earthquake; Aerial Ace; Ice Fang; Roost |
| Rhyperior | 66 | Adamant | Soft Sand | Solid Rock | Earthquake; Rock Blast; Megahorn; Thunder Punch |
| Hippowdon -> Mega Hippowdon | 67 | Impish | Hippowdonite | Quicksand (Mega only) | Earthquake; Stone Edge; Ice Fang; Slack Off |

Preserve historical species abilities and innates rather than overwriting species records. Prior review listed Whiscash (Simple, Water Veil, Anticipation), Donphan (Stamina, Overcoat, Tough Claws), Nidoqueen (Poison Touch, Filter, Unnerve), Gliscor (Immunity, Keen Eye, Sand Rush), Rhyperior (Rock Head, Sturdy, Sand Force). Donphan and Nidoqueen had historical library evidence in prior review; remaining regular assignments are unverified conversation references, not new species authority. Reconcile every slot with latest historical DS data before implementation. Preserve normal Hippowdon abilities.

Mega Hippowdon: Ground/Rock; 108/142/158/68/102/47 (625 BST); Quicksand; Solid Rock, Sand Force, Stamina; Hippowdonite; historical Stage20 art. Preserve existing approved Quicksand definition and immunities. The user explicitly approved the four moves listed above in this turn; do not infer further changes to existing ability definitions.

## Protected home fields
Preserve Shifting Sands and Erosion with prior approved mechanics, activation, independent durations and counterplay. Exact historical numerical duration table remains unresolved. Do not redefine the fields from incomplete recovery or invent duration values.

## Boundaries
Preserve Desert Scarab gameplay authority commit 342ab4f90fa692549062ec34ddcdf4fb0616c86b and its document; preserve all three Delta art statuses as unapproved. No runtime edits, main changes, playable ROM changes, GitHub Actions, art promotions or historical vote changes. Native QA required for move compatibility, selected primary availability, innate routing, Mega evolution, field mechanics and interactions, and counterplay. Ace Trainer and Pro Trainer rosters not approved by this document. Exact AI, EV/IV spreads and unresolved field durations are not newly locked here.
