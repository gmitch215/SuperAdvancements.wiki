# Converting to Bukkit

SuperAdvancements has a built-in method of converting between SuperAdvancements Advancements and Bukkit Advancements.

SuperAdvancements does not provide any events for Advancement Completion because that is handled inside the Server Code, so we interop with the existing [PlayerAdvancementDoneEvent](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/player/PlayerAdvancementDoneEvent.html) event.

## Bukkit to SuperAdvancements

```java
@EventListener
public void onAdvancementDone(PlayerAdvancementDoneEvent e) {
    org.bukkit.advancement.Advancement bukkit = e.getAdvancement();

    me.gamercoder215.superadvancements.advancement.Advancement a1 = BukkitAdvancementManager.fromBukkit(bukkit);
    // ...
}

```

## SuperAdvancements to Bukkit
```java
me.gamercoder215.superadvancements.advancement.Advancement a1 = ...
org.bukkit.advancement.Advancement bukkit = BukkitAdvancementManager.toBukkit(a1);
// ...

```