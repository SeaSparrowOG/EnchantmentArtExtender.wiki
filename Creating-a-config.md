# What are configs
Configs are JSON files found inside `Data/SKSE/Plugins/EnchantmentArtExtender/`. Any JSON file there is considered to be a config file by the framework. Configs can have any number of "Rules" in them that define how an enchantment should appear on a weapon.
# Art Objects
In order for enchantments to be vibrant and easily distinguished from one another, the framework attaches art objects to the enchantment. These follow the same rule as regular enchantments, but the Art Object attached can be different between weapons for the same enchantment.
# Rules
A rule is essentially this:
```json
{
  "WeaponArt": "MyCoolMod.esp|0x800",
  "WeaponKeywords": "WeapTypeSword",
  "EnchantmentKeywords": "MagicDamageFire"
}
```
You define what art to use, what keywords the weapon should have, and what keywords the enchantment should have. You can have more granular control by specifying *specific* weapon - such as an Iron Sword - or even a specific enchantment - such as Fiery Soul Trap. The trick is to use a combination of these parameters to maintain consistency across weapon types.
## Art Object
```json
{
  "WeaponArt": "MyCoolMod.esp|0x800"
}
```
This field is **mandatory**, and **must** resolve - otherwise the rule is ignored.

A "Weapon Art" is an Art Object (`AOBJ`) within a regular plugin - `.esp`, `.esl`, `.esm` - that gets attached to the enchanted weapon. In order to specify which object, you will use a "formatted string". The first part is the plugin the Art Object comes from (in this case `MyCoolMod.esp`), and the second part is the FormID within that plugin.

If desired, you can also use an EditorID, but the end user will then need to install [PowerOfThree's Tweaks](<https://www.nexusmods.com/skyrimspecialedition/mods/51073>).
## Weapon Keywords
```json
{
  "WeaponKeywords": "WeapTypeSword"
}
```
If you specify `WeaponKeywords`, a given weapon must have **all** specified keywords in order for it to get an Art Object. You can also specify multiple keywords:
```json
{
  "WeaponKeywords": [
    "WeapTypeSword",
    "MaterialTypeIron"
  ]
}
```
Note that if you do that, you need to have a comman after each keyword (except the last one).
## Enchantment Keywords
```json
{
  "EnchantmentKeywords": "MagicDamageFire"
}
```
Similarly to Weapon Keywords, an enchantment must have all specified keywords in order for the swap to apply, and you can specify multiple keywords in the same way.
## Weapons
```json
{
  "Weapons": "My Awesome Mod.esm|0x78D3A"
}
```
You can also specify which *specific* weapons an art can apply to. If you do, the `WeaponKeywords` field is ignored. A bonus is that you can specify a "template" and have it apply to all weapons that use said template. For instance, if you use an "Iron Sword" for this, "Iron Sword of Embers" and "Iron Sword of Sparks" will also be candidates for this swap. Similarly to `WeaponKeywords`, you can specify multiples.
## Enchantments
```json
{
  "Enchantments": "Wraith Enchantments.esl|0x765"
}
```
This is identical to `Weapons`, but for enchantments instead.
# Evaluation Order
There are 4 tiers of Rules:

- Specific Enchantments + Specific Weapons
- Specific Enchantments + Weapon Keywords
- Enchantment Keywords + Specific Weapons
- Enchantment Keywords + Weapon Keywords

The DLL looks through the rules in this order, and stops at the most "restrictive" rule it can find. If a Specific Enchantment + Specific Weapon rule is found, it won't proceed to look through Specified Enchantment + Weapon Keywords and so on. There is also a secondary tier system, where enchantments that apply to multiple keywords are prefered. For example:
```json
[
  {
    "WeaponArt": "...",
    "EnchantmentKeywords": [ "MagicDamageFire", "MagicDamageFrost" ],
    "WeaponKeywords": "WeapTypeSword"
  },
  {
    "WeaponArt": "...",
    "EnchantmentKeywords": "MagicDamageFire",
    "WeaponKeywords": "WeapTypeSword"
  }
]
```
Imagine you enchant an iron sword with Fire Damage. The first rule wouldn't actually apply, since the enchantment needs to have both the Fire and Frost keywords. However, if you have Twin Souls and you enchant it with both Fire Damage and Frost Damage, what enchantment would apply? This isn't random. Since the first one needs to match 2 keywords, it will be prefered over the second one. Similarly:
```json
[
  {
    "WeaponArt": "FlamingSword",
    "EnchantmentKeywords": "MagicDamageFire",
    "WeaponKeywords": "WeapTypeSword"
  },
  {
    "WeaponArt": "BlackfireNettlebane",
    "EnchantmentKeywords": "MagicDamageFire",
    "Weapons": "Nettlebane"
  }
]
```
In this particular example, if Nettlebane is enchanted with Fire Damage, it will **always** receive the `BlackfireNettlebane` art, since that rule only applies to *specific* weapons, and is thus prefered over keyword matching.