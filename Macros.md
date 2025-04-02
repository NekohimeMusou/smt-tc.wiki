The system includes a macro compendium with a few GM time-savers.

## Apply Buffs

Apply -kaja and -kunda effects. Can also clear buffs (Dekaja), debuffs (Dekunda), or both. This replaces manually editing fields on the sheet yourself, but if you really want that it's available as a system setting.

## Resolve Conflict

Displays the total XP and macca rewards for the selected tokens, plus a list of their item drops. A fast way to total up the loot at the end of combat.

## Grant Rewards

Add a specified amount of XP and macca to all selected tokens. Rewards are **not** divided between the actors; they each get the full amount. This goes hand-in-hand with the Resolve Conflict macro!

## Lucky Find

Roll a Lu check for each selected token that has Lucky Find; reports the total number of normal successes and the total number of crits. To make this work, add an Active Effect to your Lucky Find skill that overrides `system.mods.luckyFind` to `true`. That's how the macro knows who has it.

## Fountain of Life

This is designed to be used with an Item Piles vendor. Put an item on the vendor, check "Item is Service" in its settings, set the price to 0, make sure "Hide Items with Zero Cost" is turned off for the vendor, and put "Fountain of Life" in the "Purchase Macro" field. The macro will calculate the price and give the player a chance to accept or decline.