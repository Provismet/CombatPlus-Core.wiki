The topmost interface for melee weapons is `MeleeWeapon`.

The source code for `MeleeWeapon` can be found [here](https://github.com/Provismet/CombatPlus-Core/blob/1.20/src/main/java/com/provismet/CombatPlusCore/interfaces/MeleeWeapon.java). It is highly recommended to view the source code and use the comments as documentation.

Accompanying the interface is the [datapack tag](https://github.com/Provismet/CombatPlus-Core/blob/1.20/src/main/resources/data/combat-plus/tags/items/melee_weapon.json): `combat-plus:melee_weapon`.  
Items in this tag will also be considered melee weapons, but of course only those that implement the interface will gain access to the associated callbacks.  
It is ideal for all implementing items to all be in the datapack tag.

## Usage
Melee Weapons are applicable for the `MELEE_WEAPON` enchantment target. This includes both implementers of the interface and items in the associated tag.

## Methods
This is a brief summary of the methods and their intended purpose.

### getWeaponDamage
This method returns a float for the amount of damage the weapon should deal. This is analagous to `SwordItem.getAttackDamage` and `MiningToolItem.getAttackDamage`.

This method is currently only used by Dual Weapons to determine their offhand value.

### postChargedHit
This effect triggers from any fully charged attack, including critical hits.

If a weapon has any form of on-hit effect, then it should apply it by overriding this method.

### postCriticalHit
This effect triggers from critical hits.

On-hit effects may alternatively use this method instead of the above.

### postKill
This effect triggers when you kill an enemy with this item in your mainhand.

## Vanilla Implementation
- Axes implement the `MeleeWeapon` interface. 