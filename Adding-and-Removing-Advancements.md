# Adding and Removing Advancements

Players cannot see all advancements constructed with `Advancement.builder()` automatically, and must manually be added using `PlayerAdvancementManager`.

```java
Player player = ...
Advancement a1 = ...
Advancement a2 = ...

PlayerAdvancementManager manager = BukkitAdvancementManager.of(player);

// Makes Advancements visible on the Advancements Screen
manager.addAdvancement(a1, a2); 

// Makes Advancements not visible on the Advancements Screen
manager.removeAdvancement(a1, a2);
```