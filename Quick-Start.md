Hopefully, it's fairly straightforward if you're familiar with the rules. Each class is its own actor type, and things like your HP and MP multipliers, your XP needed to level, and the fields that appear on your sheet are determined by your class. It's designed so that, in principle, you can create a skill once, keep it in a local compendium, and drag and drop it onto your actors and they'll Just Work. See the [Active Effects wiki entry](https://github.com/NekohimeMusou/smt-tc/wiki/Active-Effects) and the included sample item compendium for examples of how to make passive skills work!

Skills will make their own dice rolls when you click on their names, and they should be nice and automatic and smooth. Anything **bolded** in the stats pane is also clickable for a roll. If you **target** one or more tokens (hover your mouse over them and press the `T` key, by default; `Shift + T` for multiple), the skill will automatically calculate the damage dealt to each target, taking affinities and Phys/Mag Resist into account. Critical hits also display the damage they would have done normally in parentheses, like `76 (23) damage`, so you don't have to recalculate if someone downgrades a crit.

## Usage Notes

- All the numbers *should* be calculated correctly (HP, MP, Lv, TNs, Power, Resists, etc).
- The Mods panel has two options, both of which are reflected in the sheet calculations:
  - TN Boosts: Applies an (n \* 20) bonus to TN rolls, to make it quicker to track and apply bonuses like Aid and Concentrate.
  - Multi: Divides all TNs by n, as an approximation for the multi-attack mechanic.
    - You can also use this as a workaround to apply the dodge TN penalty to Pinhole targets.
- Clicking the target numbers listed under the "TN" columns on the stats pane will make a success roll.
  - Hold Shift to bring up a dialog that lets you input a custom TN modifier. This can be reversed in the system settings.
- Clicking "Phys Power", "Mag Power", or "Gun Power" on the Derived Stats pane will make a power roll.
  - By default, this brings up a dialog where you can enter your attack's potency, and holding Shift rolls without the dialog. This can be reversed in the system settings.
- If a demon's Behavior field contains any text, it'll appear at the top of the Main tab for easy reference.
- Game status effects (ailments, -kaja/-kunda spells, Focus, Defending) are present, but some aren't fully implemented.

## Recommended Modules

There are countless useful modules available for Foundry, but here's a few that are especially well-suited for playing Tokyo Conception.

- [**Global Progress Clocks**](https://foundryvtt.com/packages/global-progress-clocks)
  - A reasonable substitute for a Kagutsuchi tracker until one can be integrated into the system.
- [**Item Piles**](https://foundryvtt.com/packages/item-piles)
  - If you install *one* module, make it this one for real
- [**Multi Token Status**](https://foundryvtt.com/packages/multistatus)
  - Assign the same status to multiple tokens at once. Saves time on things like buffs.
- [**Status Icon Counters**](https://foundryvtt.com/packages/statuscounter)
  - Attach counters to a status icon, wonderful for buffs/debuffs or countdowns. Compatible with Multi Token Status.
- [**Random Target**](https://foundryvtt.com/packages/random-target) or [Roll of Fate](https://foundryvtt.com/packages/fateroll)
  - Select random targets for enemies. They work in somewhat different ways.
- [**Smart Target**](https://foundryvtt.com/packages/smarttarget)
  - Make targeting friendlier, such as doing it with an alt-click instead of Foundry's default methods.
- [**Token Health**](https://foundryvtt.com/packages/token-health)
  - Assign the same amount of damage or healing to multiple tokens at once. Works for MP too.