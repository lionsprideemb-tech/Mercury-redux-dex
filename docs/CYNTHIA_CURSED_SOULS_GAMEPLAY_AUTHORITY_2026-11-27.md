# Cynthia — Cursed Souls protected Champion advantage (2026-11-27)

Explicit owner approval. Design authority only; native implementation and QA pending.

## Cursed Souls
- Activate once on Cynthia's Spiritomb first deployment, including opening deployment. Available on all three difficulty modes. Apply symmetrically to both sides, with independent standard difficulty-based protected duration; exact duration table remains unresolved.
- A Pokémon that successfully uses a status-category move during the active field loses 1/16 of its maximum HP at the end of that turn. Once per Pokémon per turn, not per target or repeated effect. Ordinary damaging moves and switching alone do not trigger it; failed status moves do not trigger it. Successful Protect and other eligible status moves, including recovery and setup, are subject to the curse. Ordinary healing resolves normally before the end-turn curse.
- Preserve Magic Guard and applicable indirect-damage immunity, ordinary move success/failure, protection, immunities, healing, stat changes and counterplay. No additional effect, guaranteed damage, or status-move ban.
- Protected from ordinary field clearing, cannot be refreshed by Spiritomb switching out and returning, expires independently of other Champion advantages. No implied change to weather, terrain, other field timers or other species mechanics.

## Champion structure
Preserve the direction of six Pokémon-linked advantages on Pro Trainer and proposed two/four/six difficulty distribution (Trainer/Ace Trainer/Pro Trainer). Cursed Souls is approved in every difficulty; other five advantages, their final distribution and exact durations remain separate review. Preserve Cynthia's Mega Milotic Divine Elegance authority b4854107617b8027e8b2c1bde9f11490e3f75dc2 and Garchomp's highest-level signature ace distinction. No additional field approved by this record.

## Native QA
Test opening and later first deployment, one-time activation, no reactivation after switching, independent expiry and protection from clearing, symmetric eligibility, successful/failed status actions including Protect/Recover/setup and multi-target actions, damaging moves with secondary status, generated/called moves and repeat triggers, fainting/switching and per-battler identity tracking, end-turn ordering, final-turn expiry, max-HP rounding, indirect-damage immunity and suppression, interaction with other protected fields and legitimate AI. These edge-case tests do not allocate IDs or authorize additional mechanics. Preserve all prior artwork and gameplay decisions. No GitHub Actions, main changes, purchases, production IDs, runtime changes or playable ROM modifications.
