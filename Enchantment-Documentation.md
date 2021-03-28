# Aqua Aspect
Aqua Aspect is like sharpness, smite etc. but for fire and end mobs (CustomEntityGroup.HURT_BY_WATER). The added damage is equal to `Level * 2.5`, the same as the sharpness enchantment.

# Curse of Bluntness
The Curse of Bluntness causes the attack damage of a weapon to decrease by 5.

# Butcher
Butcher is like sharpness, smite etc. but for animals. The added damage is equal to `Level * 2.5`, the same as the sharpness enchantment.

# Frost
Frost gives the target slowness (with potency equal to `(level - 1) / 2` and duration equal to `20 * 2 * level`) it also causes the mob to trail snow for `20 * 2 * level` seconds using the custom `ISnowy` interface.

# Haphazard
Haphazard is a fairly complex enchantment. Whenever the weapon it is applied to is used to attack something, it chooses an event from a list randomly. The documentation for these events are on a separate page labelled `Haphazard Events`

# Marathon
Marathon is a boot enchantment that decreases hunger used while sprinting. It causes hunger used to be halved.

# Curse of Slipperiness
The item the curse is applied to has an 8% chance to be dropped from the user's inventory when they use it to attack something.

# Curse of Frost
Causes the player to trail snow using the custom `ISnowy` interface when the item is equipped.

# Swift
Makes the player move faster when their boots have this enchantment. Under the hood, it gives the player the Swiftness effect constantly, invisibly, with potency equal to `level - 1`.

# Vampire
When the target is killed, the user gains `0.5 * level` health (player health is measured out of 20). This will likely be changed to give a percentage of the target's health to make it more balanced

# Warp
When the target is attacked, it has a 25% chance to be teleported away using the `ITeleportRandom` interface. The teleport logic is the same as the Enderman random teleportation.
