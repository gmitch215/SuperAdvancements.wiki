# Granting and Revoking Advancements

Advancements can be achieved through their criteria, but can also be manually granted and revoked, most commonly applicable when a custom path to achieving the Advancement is necessary.

## Granting Advancements

```java
Player player = ...

PlayerAdvancementManager manager = BukkitAdvancementManager.of(player);

// Grants the Advancement 'advancement'
manager.grant(advancement);

// Also accepts Keys of Advancements that were registered
manager.grant(new NamespacedKey(plugin, "myadvancement"));
```

## Revoking Advancements

```java
Player player = ...

PlayerAdvancementManager manager = BukkitAdvancementManager.of(player);

// Revokes the Advancement 'advancement'
manager.revoke(advancement);

// Also accepts Keys of Advancements that were registered
manager.revoke(new NamespacedKey(plugin, "myadvancement"));
```