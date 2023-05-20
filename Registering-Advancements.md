# Registering Advancements

The Minecraft Server has a built-in list of advancements that are available on the server. SuperAdvancements will automatically register advancements added through `PlayerAdvancementManager#grant`, `PlayerAdvancementManager#getProgress`, and other advancement-related methods. However, manual registration and unregistration are also possible.

## Registering Advancements

```java
Advancement a1 = ...

// Will throw if a1 is already registered
BukkitAdvancementManager.register(a1);
```

## Unregistering Advancements

```java
Advancement a1 = ...

// Will throw if a1 is not registered
BukkitAdvancementManager.unregister(a1);

// Also accepts keys of Advancements
BukkitAdvancementManager.unregister(a1.getKey());
```