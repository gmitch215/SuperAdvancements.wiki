# FAQ

A list of potential Frequently Asked Questions about SuperAdvancements and Advancements in Minecraft.

More in-depth and technical explanations for Vanilla Minecraft-specific topics are available at [Advancement/JSON format](https://minecraft.fandom.com/wiki/Advancement/JSON_format) on the Minecraft Wiki.

## Why can't multiple root advancements exist in the same tab?

Minecraft sees each advancement without a parent as its own Advancement Tab. Thus, it creates a new Advancement Tab for every advancement that doesn't have a parent, or is a "root advancement." Without mods, it is currently impossible in Vanilla Minecraft to have multiple root advancements in the same advancement tab.

## Why do Advancements Require Criteria?

Advancements without criteria, by default, can't be granted, even manually with `AProgress#grant`. Thus, you cannot construct Advancements through SuperAdvancements without specifying at least one criterion. If you plan on having a custom progress for reaching your advancement, it is recommended you add the criteria `ATrigger.impossible()`

## `ATrigger.tick()` vs `ATrigger.location()`

Both Triggers exist in Vanilla Minecraft. `ATrigger.tick()` will cause the advancement criteria to be marked as complete within **1 tick** of the Advancement being completed. `ATrigger.location` will cause the advancement criteria to be marked as complete within **1 second** of the Advancement being completed. 1 Minecraft Tick is equal to about 1/20 of a second, or 50ms, the fastest processing speed at which Vanilla Minecraft computes server updates.

While there is a lack of real-life usage for both triggers, they are provided simply because they are available.