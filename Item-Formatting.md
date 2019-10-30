# General
* `"material","amount","ItemMeta",...`
* Example: https://github.com/huynhqtienvtag/ChestCommands/blob/master/Plugin/src/main/resources/menu/custom_gui.yml
# Item Meta

***

### Name & Lore
* Name Format: `"...,name: displayname,..."`
* Lore Format: `"...,,lore: lore1 lore2,..."`

Note: You can use "_" to create spaces

Example: `"paper,1,name: &c&lTest,lore: This_is_lore_1 This_is_lore_2"`

***

### Leather Color
* Format: `",...,color: R G B,..."`

Example: `"...,color: 50 50 50,..."`
***
### Potion
* Format: `"...,effect: type|duration|amplifier type1|duration1|amplifier1 ...,..."`
* You can use spaces to create more potion effects
* Type: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html

Example: `"...,effect: SPEED|300|1 NIGHT_VISION|300|1,..."`

***
### Enchantment
* Format: `"...,enchant: type|level type1|level1 ...,..."`
* Type: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html

Example: `"...,enchant: Knockback|1 Smite|1,..."`

***
### Banner
* Base Color: `"...,base-color: color,..."`
* Color: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/DyeColor.html

Example: `"...,base-color: BLACK,..."`

* Pattern: `"...,pattern: pattern|color pattern1|color1,..."`
* Color: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/DyeColor.html
* Pattern Type: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/block/banner/PatternType.html

Example: `"...,pattern: CREEPER|GREEN DIAGONAL_LEFT|BLACK,..."`

***
### Item Flag
* Format: `"...,flag: itemFlag itemFlag1,..."`
* Item Flag: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/ItemFlag.html

Example: `"...,flag: HIDE_ATTRIBUTES HIDE_DESTROYS HIDE_ENCHANTS,..."`
***
### Skull
* Format: `"...,skull: skullOwner,..."`
* You can use `hdb-<head_id>` as a 'skullOwner' if you have installed HeadDatabase
* You can use `hp-<head_name>` as a 'skullOwner' if you have installed HeadsPlus
* You can use `eh-<head_id>` as a 'skullOwner' if you have installed EpicHeads
* You can use `eh-global-<head_id>` as a 'skullOwner' if you have installed EpicHeads
* You can use `eh-local-<head_id>` as a 'skullOwner' if you have installed EpicHeads
* You can use URL as a 'skullOwner' if you want to get heads from Internet (minecraft-heads, etc)

Example: `"...,skull: Notch,..." or "...,skull: hdb-1,..."`
***
### Firework
* Format: `"...,firework: type|color|fade|flicker|trail type1|color1|fade1|flicker1|trail1,..."`
* Type: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/FireworkEffect.Type.html
* Color and Fade Format: `{R}.{G}.{B}`
* You can add more color by using hyphen: `{R}.{G}.{B}-{R}.{G}.{B}`
* Flicker and Trail: `true` or `false`

Example: `"...,firework: ball_large|0.255.0-0.0.255|125.255.0|true|false star|255.0.0|0.255.0|false|true,..."`
***
### Unbreakable
* Format: `"..., unbreakable,..."`

Example: `"diamond_sword, 1, unbreakable,..."`
