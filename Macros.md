The system includes a macro compendium with a few GM time-savers.

## Apply Buffs

Apply -kaja and -kunda effects. Can also clear buffs (Dekaja), debuffs (Dekunda), or both. This replaces manually editing fields on the sheet yourself, but if you really want that it's available as a system setting.

## Apply Healing Fountain

Calculate the healing cost for the selected tokens, heal them up, and deduct the macca from their total. If they can't afford the healing, the output will say so and they won't be healed or charged. Resurrection is currently not accounted for.

## Resolve Conflict

Displays the total XP and macca rewards for the selected tokens, plus a list of their item drops. A fast way to total up the loot at the end of combat.

## Grant Rewards

Add a specified amount of XP and macca to all selected tokens. Rewards are **not** divided between the actors; they each get the full amount. This goes hand-in-hand with the Resolve Conflict macro!

## Lucky Find
Roll a Lu check for each selected token that has Lucky Find; reports the total number of normal successes and the total number of crits. To make this work, add an Active Effect to your Lucky Find skill that overrides `system.mods.luckyFind` to `true`. That's how the macro knows who has it.