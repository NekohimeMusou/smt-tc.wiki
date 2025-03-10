The system is designed so you can use Foundry's built-in Active Effects feature (the Effects tab on actor and item sheets) to do fun things, such as HP and MP modifiers for bosses and especially passive skills: if you create an Active Effect on a skill, by default it'll automatically apply itself to any actor that "owns" the skill. I recommend using the [Koboldworks - Data Inspector] module or the console to uncover the data paths you need to use, since this system is under heavy development and some of them are subject to change. For convenience's sake, here's a few that are related to specific skills in the book, have their functionality implemented, and are unlikely to change:

- **Might:** `system.mods.might` (Boolean)
  - This applies to Phys Attacks (including basic strikes) regardless of affinity (it's compatible with e.g. the Breath Group and Freikugel).
- **Lucky Find:** `system.mods.luckyFind` (Boolean)
- **Expert Dodge:** `system.tn.dodge` (Number)
- **Sure Shot:** `system.tn.gun` (Number)
- **Powerful Strikes/Spells/Item Pro:** `system.powerBoost.phys`, `system.powerBoost.mag`, `system.powerBoost.item` (Boolean)
- **Amplify Group skills:** `system.hpMultiplier` and `system.mpMultiplier`
- **Pierce:** `system.mods.pierce`.
  - This is my own interpretation and not from the game, so it's ignored if the variant rule is turned off in the system settings (the default).

[Koboldworks - Data Inspector]: https://gitlab.com/koboldworks/agnostic/data-inspector