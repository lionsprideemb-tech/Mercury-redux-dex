# Cynthia — Heavenly Blessing protected Champion advantage (2026-11-27)

Explicit owner approval. Design authority only; native implementation and QA pending.

## Heavenly Blessing
- Pro Trainer difficulty only. Activate once on Cynthia's Togekiss first deployment. Apply symmetrically to both sides with an independent protected difficulty-based duration; exact duration table remains unresolved. Ordinary field-clearing cannot remove it. Switching Togekiss out and back cannot reactivate or refresh it.
- Incoming super-effective damaging attacks deal 20% less damage (0.8x modifier). Evaluate the final effective type matchup; apply the field modifier once to each eligible damage calculation, not separately per defending type weakness, nor repeatedly to the same hit. Neutral, resisted and immune interactions remain unchanged. Illustrative matchup multipliers: 2x becomes 1.6x, 4x becomes 3.2x. Preserve effective move typing, ordinary type-effectiveness exceptions and ability immunities.
- Stack multiplicatively with eligible ordinary defensive abilities and other legitimate reductions. For example, eligible Filter or Solid Rock 0.75x combines with 0.8x for 0.6x of otherwise calculated super-effective damage; full-HP Multiscale 0.5x combines with 0.8x for 0.4x. No additive reduction or immunity created.
- Critical hits remain subject to this protected field modifier; preserve ordinary critical-hit rules for other modifiers. Fixed-damage attacks retain normal mechanics. No changes to residual damage, weather, poison, burn, binding or other indirect damage. Preserve ordinary damage rounding, protection, Substitute and counterplay.
- Cursed Souls 1/16 max HP after eligible successful status moves and Garden of Thorns three-turn binding with 1/16 residual remain unchanged. The latter's successful special attack eligibility remains independent of Heavenly Blessing's reduction.

## Preservation
Preserve Cursed Souls 33a56746ecfb1776f548842ea282ef81529def72, Garden of Thorns 1a45eab94cfdabd23d8f09240ba223da507c40c2, Mega Milotic Divine Elegance b4854107617b8027e8b2c1bde9f11490e3f75dc2, Garchomp's highest-level signature ace distinction and all prior species/artwork decisions. Six Pokémon-linked advantages on Pro Trainer; proposed two/four/six difficulty distribution. Remaining Lucario, Mega Milotic and Garchomp fields require separate approval. No alterations to Togekiss's species package.

## Native QA
Verify first deployment, no reactivation, symmetric scope, independent field timing and protected clearing, neutral/resisted/immune and single/double/additional type weakness matchups, effective type and type-changing moves, unusual effectiveness rules, critical hits, fixed-damage exclusions, multihit/multitarget damage without duplicate application, multiplicative defensive stacking, integer rounding, damage protection, ability suppression, residual exclusions, coexistence with prior fields and legitimate AI. Native runtime integration and exact duration table remain pending. No GitHub Actions, main changes, purchases, production IDs, native runtime edits, artwork changes or playable ROM modifications.
