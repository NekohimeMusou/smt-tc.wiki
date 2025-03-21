A lot of people using this are new to Foundry, and the module ecosystem is daunting. Here's a list of mods I think are both *really* useful and don't need a lot of Foundry knowledge to configure.

## Tokyo Conception-Specific

These are ones that vibe especially well with the SMT: TC system in particular, at least with my GM style. Most of them add functions that it would be reinventing the wheel to implement inside the system and/or greatly speed up play. **Item Piles** is the MVP of MVPs; it saves *huge* amounts of session time that would otherwise be spent on bookkeeping.

### [Easy Target](https://foundryvtt.com/packages/easy-target)

This system makes heavy use of targeting, and Foundry's default controls for targeting are a little awkward. This lets you alt-click a token to target it instead.

### [Item Piles](https://foundryvtt.com/packages/item-piles)

Drop lootable containers into scenes, trade items between players, create shops, provide MMORPG-style player storage vaults, and **way** more. It even handles gems and lets you make Rag's Jewelry-style shops that charge specific gem combinations for a given item. This goes with the SMT: TC system like a soup spoon goes with soup.

### [Multi Token Status](https://foundryvtt.com/packages/multistatus)

Lets you add or remove statuses/afflictions from multiple tokens at once; compatible with Status Icon Counters. Less necessary now that skills can apply effects, but still a useful mod.

### [Roll of Fate](https://foundryvtt.com/packages/fateroll)

Randomly chooses a token out of the ones you have selected. Fast and easy way to randomly target enemy attacks and the like.

### [Status Icon Counters](https://foundryvtt.com/packages/statuscounter)

I use this to keep track of -kaja/-kunda stacks. If and when I get automation for -kaja and -nda buffs working, it'll require this module.

### [Token Health](https://foundryvtt.com/packages/token-health)

Lets you quickly assign damage to one or more tokens; select them, hit enter, type in the damage amount, and hit enter again. Keeps you from having to go adjust each token's individual HP if e.g. a lot of the same enemy take the same amount of damage from an AOE.

## Others

Some of these are as essential to me, personally, as the ones above. they just don't have SMT: TC-specific reasons to recommend them, or they're of situational use, or they need more configuration.

### [Baileywiki Mass Edit](https://foundryvtt.com/packages/multi-token-edit)

Lets you edit the properties of multiple tokens at once, and also gives you the option to apply the changes to the actor's prototype token as well, which can save tons of time.

### [Break Time](https://foundryvtt.com/packages/breaktime)

Call a break and show players a dialog that lets them indicate when they're back. I also use it for ready checks at the start of a session.

### [Crunch My Party!](https://foundryvtt.com/packages/crunch-my-party)

Lets you collapse a group of tokens into a single one so it's easier to navigate around a map. Really useful for dungeon crawling where the players are moving as a group. Weird and unpredictable behavior can happen when more than one person tries to move a token at once; nominate a single player to control the party token and give them ownership of it.

### [Dice So Nice!](https://foundryvtt.com/packages/dice-so-nice)

Infinitely customizable 3D dice rolls. Really just a fun visual mod, but almost everyone I know uses it XD

### [Find the Culprit](https://foundryvtt.com/packages/find-the-culprit)

If you're having an issue or bug, this can help you narrow down which module is causing it, if any. Please try this before submitting a bug report! 💖

### [Health Estimate](https://foundryvtt.com/packages/healthEstimate)

Lets you show some information about enemies' health to players without showing their entire health bar. For example, you can use it to let PCs know if an enemy is below half health, or even just whether they've taken any damage, to head off "which guy did we hurt" questions.

### [Koboldworks - Data Inspector](https://gitlab.com/koboldworks/agnostic/data-inspector)

Puts an icon in actor/item title bars that lets you see their data structure, which gives you an easier way to find data paths for active effects than using the console.

### [Mana's Compendium Importer](https://foundryvtt.com/packages/mkah-compendium-importer)

Lets you import *and* export world compendium packs. This is my recommended means of sharing demons, items/skills, etc. between worlds.

### [Monk's Combat Details](https://foundryvtt.com/packages/monks-combat-details)

Adds *lots* of options for configuring the behavior of the combat tracker. The main reason I didn't put it in the S tier is because the sheer amount of them can be daunting.

### [Monk's Little Details](https://foundryvtt.com/packages/monks-little-details)

Tidies up some miscellaneous things about the UI, but the big draw for me is being able to see the names next to the status icons on the token HUD.

### [Monk's Player Settings](https://foundryvtt.com/packages/monks-player-settings)

Lets your players (and you) save your client settings between game worlds.

### [PopOut!](https://foundryvtt.com/packages/popout)

Lets you pop out Foundry windows into their own separate browser windows. Doesn't work in the Electron client.

### [Sync Token Names](https://foundryvtt.com/packages/sync-token-names)

When you change the name of an actor from the actor list, this updates the name of its prototype token to match.

### [Tokenizer](https://foundryvtt.com/packages/vtta-tokenizer)

Adds a powerful token creator to Foundry. The [Token Frames](https://foundryvtt.com/packages/token-frames) module adds a bunch of extra frames to it.

### [Token Warp](https://foundryvtt.com/packages/tokenwarp)

Lets you change the speed at which tokens move, and have them teleport if you drag them across a wall (so players don't see everything in between if you don't want them to.)

### [Z Scatter](https://foundryvtt.com/packages/z-scatter)

Scatters tokens around when they occupy the same grid square; otherwise they form a stack and you have to dig out the one you want.