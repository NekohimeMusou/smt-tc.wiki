Hopefully, it's fairly straightforward if you're familiar with the rules. Each class is its own actor type, and things like your HP and MP multipliers, your XP needed to level, and the fields that appear on your sheet are determined by your class. It's designed so that, in principle, you can create a skill once, keep it in a local compendium, and drag and drop it onto your actors and they'll Just Work. See the [Active Effects entry](https://github.com/NekohimeMusou/smt-tc/wiki/Active-Effects) and the included sample item compendium for examples of how to make passive skills work!

Skills will make their own dice rolls when you click on their names, and they should be nice and automatic and smooth. Anything **bolded** in the stats pane is also clickable for a roll. If you **target** one or more tokens (hover your mouse over them and press the `T` key, by default; `Shift + T` for multiple), the skill will automatically calculate the damage dealt to each target, taking affinities and Phys/Mag Resist into account. Critical hits also display the damage they would have done normally in parentheses, like `76 (23) damage`, so you don't have to recalculate if someone downgrades a crit.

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