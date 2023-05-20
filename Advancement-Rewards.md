# Advancement Rewards

Minecraft has a built-in method of adding rewards for completing Advancements.

```java
Advancement a1 = ...

// Represents an empty reward
a1.setReward(AReward.EMPTY);

// Will grant the player 20 experience points upon advancement completion
AReward r1 = new AReward(20); 
a1.setReward(r1);

// Will grant the player 30 experience points and give them any items from the specified keys of the loot table
AReward r2 = new AReward(30, Set.of(LootTables.WOLF.getKey());
a1.setReward(r2);

// Will grant the player 35 experience points and make any recipes with the matching keys visible and usable
AReward r3 = new AReward(35, Set.of(), Set.of(NamespacedKey.minecraft("myrecipekey"));
a1.setReward(r3);
```