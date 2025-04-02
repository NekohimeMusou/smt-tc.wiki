This is mostly meant to replace the daunting list of Stuff in the "recommended modules" page with something friendlier, so a lot of the answers are going to be "try module X". That's mostly because I haven't had a ton of questions yet X3c

## General Quality of Life

This is kind of a mixed bag of things that streamline ultra common things you do in Foundry. Most of them are system-agnostic.

### Can I not roll dice without having to click in the chat box and type stuff like "/r 2d10x"?

[Dice Tray](https://foundryvtt.com/packages/dice-calculator) makes it super convenient to roll dice. There's a customizable tray of buttons right beneath the chat box, and clicking the nearby d20 icon opens up a whole entire calculator.

### OMG WHAT ARE THE STATUS EFFECT ICONS SUPPOSED TO REPRESENT

[Monk's Little Details](https://foundryvtt.com/packages/monks-little-details) can show the name of the status next to the icon. It does a few other aesthetic/QoL things, but that's absolutely the main reason I use it.

### OMG WHY DO I HAVE TO RIGHT CLICK EACH INDIVIDUAL TOKEN WHEN SOMEONE USES A BUFF

Try [Multi Token Status](https://foundryvtt.com/packages/multistatus). It lets you apply a status to all selected tokens at once instead of needing to do it one by one.

### It's a slog having to make token images outside Foundry and import them separately from the actor portrait.

Give [Tokenizer](https://foundryvtt.com/packages/vtta-tokenizer) a shot. It's a powerful token creator, like Token Stamp or TokenTool, right inside Foundry. Get [Token Frames](https://foundryvtt.com/packages/token-frames) along with it for a ton more frames.

## Items and Inventory Management

### (Anything that has to do with looting, shopping, or item and currency management)

Item Piles Item Piles [Item Piles](https://foundryvtt.com/packages/item-piles). It's an optional dependency for a reason! You can drop tokens on the canvas that players can loot and you can create automated shops, including ones with custom prices like Rag's. No in-depth Foundry knowledge required; support is built into the system! The compendium also includes a couple example vendors and a macro you can use for Fountains of Life. Read [its thorough documentation](https://fantasycomputer.works/FoundryVTT-ItemPiles/#/) too.

### When I drop an item from one actor sheet onto another, it makes a duplicate! What gives?

That's Foundry's default behavior and I'm the one who has yet to write a custom drag and drop handler so that's on me. For now, use Item Piles' trade feature or drop it on the ground for them to pick up.

## Canvas and Tokens

### What's a good way to keep track of how many buff stacks someone has?

[Status Icon Counters](https://foundryvtt.com/packages/statuscounter)! It has an API, so hopefully I can add system integration for it sooner or later.

### Is there a quicker and/or more transparent way to select targets for enemies who act randomly?

Yeah! [Roll of Fate](https://foundryvtt.com/packages/fateroll) gives you a button you can use to select a random token out of the ones you've lassoed.

### OMG WHY DO I HAVE TO RIGHT CLICK EACH INDIVIDUAL TOKEN TO APPLY DAMAGE

You can apply the same amount of damage or healing to multiple tokens using [Token Health](https://foundryvtt.com/packages/token-health). Unfortunately, its automatic damage resist function isn't *quite* compatible with Tokyo Conception. Use `hp.value` and `hp.max` instead of `health.value` and `health.max` in the settings; you can adjust MP just as easily if you use it as the second health pool.

### The controls for targeting tokens are awkward.

[Easy Target](https://foundryvtt.com/packages/easy-target) lets you target stuff with an alt-click instead of Foundry's default method.

### I use maps for dungeon crawling, and moving as a group is cumbersome.

[Crunch My Party!](https://foundryvtt.com/packages/crunch-my-party) lets you collapse the party into a single token and vice versa with one click. I use it when I run B/X D&D too, and it saves tons of time.

## GM Tools/Debugging

Quality of life improvements targeted at GMs, and a few tools useful for debugging, module development, and/or making custom items.

### Do I really have to re-create all my demons and skills for each game I run? Isn't there a way to share them?

**Yes, there is!** Use [Mana's Compendium Importer](https://foundryvtt.com/packages/mkah-compendium-importer) to export your world compendium packs to a convenient JSON file you can then import in another world.

### I keep forgetting whether or not my actors are linked to their tokens.

[Actor Link Indicator](https://foundryvtt.com/packages/actor-link-indicator) to the rescue! It adds an icon to the title bar of actor sheets that changes color depending on whether they're linked.

### Can I change the same property on multiple tokens at once instead of opening the settings for each individual one?

You can with [Baileywiki Mass Edit](https://foundryvtt.com/packages/multi-token-edit). It even has the option to apply the new settings to the actor's prototype token as well, so any new tokens you drop for that actor will have the change applied.

### I want to make a custom active effect. How do I find the data paths for them?

You can use the Javascript console, but [Koboldworks - Data Inspector](https://gitlab.com/koboldworks/agnostic/data-inspector) is much more convenient. It puts an icon in the title bar of an actor sheet that lets you see its internal data structure, and works with any system.

### I think I'm experiencing a bug or module conflict, but I'm not sure what module(s) are causing it or if it's a system bug.

You can use [Find the Culprit](https://foundryvtt.com/packages/find-the-culprit) to narrow it down. It deactivates some of your modules, then asks if you're still having the problem; repeat until you've found the glitchy module(s), or no module, which could mean it's a system bug >.>;

## Bells and Whistles

### Can I make my party token rotate like the map icon in the game?

Yep! [About Face](https://foundryvtt.com/packages/about-face) lets you make a token rotate to match its facing, or you can attach an arrow to it that points in the direction it's facing instead of rotating the whole thing. This is in the cosmetic section because the game rules themselves don't care about facing.

### Online is cool and all but I like watching dice roll.

You're in luck, because [Dice So Nice!](https://foundryvtt.com/packages/dice-so-nice) gives each player a set of *highly* customizable 3d dice. There are even modules with different themes you can use!

### I want to add some flair to the party's to-do list.

[Forien's Quest Log](https://foundryvtt.com/packages/forien-quest-log) gives you and your players a fun, videogame-style quest log you can do all sorts of stuff with.