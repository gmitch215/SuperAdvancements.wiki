# Advancement Creation

This page will demonstrate creating Advancements with SuperAdvancements.

The `Advancement.builder()` method is the primary way to create advancements.

## Creating a Root Advancement
```java
Advancement root = Advancement.builder()
        .key(namespacedkey) // The NamespacedKey to identify your Advancement
        .criteria("impossible", new ACriteria(ATrigger.impossible())) // An example criteria
        .display(BukkitDisplay.builder(AFrame.TASK)
                    .title("Test Advancement") // BukkitDisplays use Strings to format Titles and Descriptions
                    .description("SuperAdvancements works wonders!")
                    .coordinates(0, 0) // The coordinates on the display screen in the player menu; X is right-left and Y is down-up
                    .backgroundTexture("textures/block/deepslate.png") // The background texture of the advancement screen tab
                    .icon(new ItemStack(Material.DIAMOND)) // The icon of the Advancement
                    .build())
        .reward(new AReward(30)) // Optional built-in reward upon advancement completion
        .build();

// Positive X coordinates move right and Positive Y coordinates move down (and vice versa for negative)

// Background Textures for advancements only apply to the root since Minecraft automatically creates individual tabs for each root advancement
// Advancements with parents with this value set will have their background texture ignored

// Criteria in Advancements are thought of as a Map<String, ACriteria>, their key names can be anything you want
// Either a human-identifiable key, or another common option in Vanilla is to use UUID.randomUUID().toString()
// **No naming conventions for keys currently exist, so you can make your own**
```

## Creating a Child Advancement
```java
Advancement child = Advancement.builder()
        .key(namespacedkey) // The NamespacedKey to identify your Advancement
        .parent(root) // The Root Advancement object as your parent
        .criteria("impossible_again", new ACriteria(ATrigger.impossible()))
        .display(BukkitDisplay.builder(AFrame.TASK)
                    .title("Test Advancement #2")
                    .description("SuperAdvancements works wonders again!")
                    .coordinates(2, 0) // Move right 2 spaces
                    .icon(new ItemStack(Material.EMERALD))
        .build())
        .build();
```

## Creating an Advancement with Multiple Criteria
```java
Advancement child2 = Advancement.builder()
                .key(namespacedkey) // The NamespacedKey to identify your Advancement
                .criteria("tick", new ACriteria(ATrigger.tick()))  // Requirement: Immediately Granted once Advancement is added
                .criteria("make_beacon", new ACriteria(ATrigger.constructBeacon(Range.ANY))) // Requirement: Construct a Beacon of any size
                .display(BukkitDisplay.builder(AFrame.CHALLENGE)
                        .title("Test Advancement #3")
                        .description("SuperAdvancements is amazing!")
                        .coordinates(0, 2) // Move down 2 spaces
                        .icon(new ItemStack(Material.NETHERITE_INGOT))
                        .build()
                )
                .reward(new AReward(40)) // Grant 40 experience points when completed
                .parent(root)
                .build();

// Advancements with multiple criteria will have a display bar showing how many criteria it has and how many the player has completed.
// You can disable this by adding AFlag#MERGE_CRITERIA

```

## 📷 Example Result
![2023-05-20_17 39 01](https://github.com/GamerCoder215/SuperAdvancements/assets/54124162/73666995-90dc-4250-ac47-2fbd9ba9e5a2)
![2023-05-20_17 39 05](https://github.com/GamerCoder215/SuperAdvancements/assets/54124162/4d3f387f-6c70-4c6b-94b7-5e2c7685f285)
![2023-05-20_17 39 07](https://github.com/GamerCoder215/SuperAdvancements/assets/54124162/53271d45-6a17-4159-aadc-f7a83fa611b2)
