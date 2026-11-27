# Cynthia — Sacred Sanctuary protected Champion advantage (2026-11-27)

Explicit owner approval. Design authority only; native implementation and QA pending.

## Sacred Sanctuary
- Trainer, Ace Trainer and Pro Trainer. Activate once on Cynthia's successful Milotic Mega Evolution, not regular Milotic's deployment. Symmetric application to all eligible active Pokémon on both sides, independent protected difficulty-based duration; exact duration table remains unresolved. Ordinary field clearing cannot remove it; switching or redeploying Mega Milotic cannot refresh or reactivate it. Weather and terrain remain unchanged.
- At the end of each active turn, restore 1/16 of each eligible active Pokémon's maximum HP, once per Pokémon. Passive field recovery, additive with independently eligible passive recovery such as Leftovers and Aqua Ring. Preserve ordinary HP caps, rounding, fainting and healing prevention including Heal Block, Psychic Noise and Mercury bleeding mechanics where applicable. No resurrection, bench healing, status cure or trap removal.
- Divine Elegance's 1.3x direct HP-restoring move modifier does not apply to Sacred Sanctuary. Preserve its 25% actual damage-based Water/Fairy healing and direct move recovery unchanged. No recursive recovery or double counting.
- Resolve recovery and residual damage as separate events, not automatic cancellation. Exact end-turn ordering, rounding, final-turn expiry and fainting interactions remain native QA gates; recovery cannot revive a Pokémon that has already fainted.

## Preservation and overlap
- Cursed Souls (33a56746ecfb1776f548842ea282ef81529def72): 1/16 HP penalty after successful status move, independently timed.
- Garden of Thorns (1a45eab94cfdabd23d8f09240ba223da507c40c2): special damage inflicts eligible three-turn bind, 1/16 residual, no refresh; Sacred Sanctuary does not remove binding.
- Revised Heavenly Blessing (d7769ba96d5d31dc6d25f0db0a88529c82dfa204): neutral/resisted damage 0.8x; super-effective unchanged.
- Aura Mastery (525187ed8135ae4a9ff0a6b6b12fa766d7d4c645): ignore positive defensive stages and +1 Speed per successful super-effective damaging move, independently timed.
- Preserve Mega Milotic Divine Elegance design b4854107617b8027e8b2c1bde9f11490e3f75dc2, Water/Fairy 640 BST, Marvel Scale/Competitive/Serene Grace innates, stone/artwork and all other approved historical decisions. Garchomp remains highest-level signature ace. Proposed two/four/six advantage distribution; Garchomp's final field is separate review.

## Native QA
Verify successful Mega Evolution trigger, failed/blocked transitions, no premature trigger or refresh, symmetric active-battler healing, independent timers and protected clearing, rounding, missing HP cap, fainted/reserve exclusions, additive item/ability/move healing, healing blockers and bleeding, Divine Elegance classification and no recursion, interactions with curse/binding/weather/status, exact end-turn ordering and final turn, multiple battlers and legitimate AI. Native runtime reconstruction and actual integration remain pending. No GitHub Actions, main changes, purchases, production IDs, runtime edits, artwork changes or playable ROM modifications.
