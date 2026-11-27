# Cynthia — Ace Trainer difficulty gameplay authority (2026-11-27)

Explicit owner approval. Design authority only; native implementation and QA pending.

## Approved team
Shared player level cap 75 in all three difficulties. Garchomp remains uniquely highest-level signature ace; Mega Milotic remains the Champion Mega.

| Pokémon | Level | Nature | Held item | Primary | Moves | Innates |
|---|---:|---|---|---|---|---|
| Spiritomb | 73 | Bold | Leftovers | Prankster | Dark Pulse; Shadow Ball; Pain Split; Disable | Cursed Body; Unnerve; Magic Guard |
| Roserade | 73 | Timid | Focus Sash | Natural Cure | Giga Drain; Sludge Bomb; Toxic Spikes; Spikes | Chlorophyll; Toxic Chain; Flower Veil |
| Togekiss | 74 | Timid | Heavy-Duty Boots | Serene Grace | Air Slash; Moonblast; Aura Sphere; Nasty Plot | Healer; Aroma Veil; Inner Focus |
| Lucario | 74 | Jolly | Life Orb | Adaptability | High Jump Kick; Meteor Mash; Bullet Punch; Earthquake | Justified; Scrappy; Combat Specialist |
| Mega Milotic | 74 | Bold | Miloticite | Divine Elegance | Scald; Moonblast; Calm Mind; Recover | Marvel Scale; Competitive; Serene Grace |
| Garchomp | 75 | Jolly | Yache Berry | Rough Skin | Draconic Fangs; Tectonic Fangs; Stone Edge; Swords Dance | Battle Armor; Strong Jaw; Inner Focus |

Preserve existing species data and selectable primaries; regular Lucario Combat Specialist authority d6f018632af4c64d8d0b9c7ffc981e379b9ebe42, existing 1.3x eligible punch/kick damage, native flags and legal access pending. Preserve approved Mega Milotic authority b4854107617b8027e8b2c1bde9f11490e3f75dc2; start as regular Milotic, no implied change to regular form. Historical MOVE_DRACONIC_FANGS and MOVE_TECTONIC_FANGS candidates and Strong Jaw eligibility subject to native QA. No new learnset or ability adjustments authorized.

## Battle strategy and fields
Spiritomb opening lead; disruption, hazard preparation, Togekiss setup pressure, Lucario type coverage and priority, Mega Milotic recovery, Garchomp finishing pressure. Adaptive switching and legal move selection; roles are not forced order after lead. Preserve ordinary AI information limits and no action reading or hidden privileges. Four protected fields enabled: Cursed Souls on Spiritomb first deployment, Aura Mastery on Lucario first deployment, Sacred Sanctuary on successful Milotic Mega Evolution, Relentless Assault on Garchomp first deployment. Garden of Thorns and Heavenly Blessing disabled on this tier. Preserve consolidated six trials and Fallen Guardians 9e9f1733f998db82d535e540507bf6b268315232, independent timers and symmetric effects, terminate upon associated Cynthia Pokémon fainting or timer expiry, no reactivation, existing stat boosts and ordinary remaining binds. Switching may preserve still-active fields but cannot refresh them. Preserve Trainer authority d33a4340b6406082b29431c450c34b663b0acc21 as synchronized with Combat Specialist 62026f6d9a1a57d92cc66d863be6d0ad9633c002. Pro Trainer team remains separate design review.

## Native QA
Validate legal move access, exact move flags and parameters, items including Boots, Focus Sash, Life Orb and Yache, species/primary/innate bindings and toggle, Combat Specialist 1.3x and single application with Adaptability, High Jump Kick crash and Bullet Punch priority, imported fang mechanics, Mega stone/transition and recovery, level cap, ordinary adaptive AI, field triggers and expiry including same-species party identity and mid-action fainting, combined counterplay and difficulty balance. Exact duration table, EV/IV and native implementation unresolved. Preserve all historical artwork, species decisions and prior mechanics. No GitHub Actions, main changes, production IDs, purchases, runtime edits or playable ROM modifications.
