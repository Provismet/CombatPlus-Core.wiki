The `DualWeapon` interface extends the `MeleeWeapon` interface. Similarly, its associated datapack tag is subsumed by the melee weapon tag. All dual weapons are also classed as melee weapons.

The source code for the interface can be found [here](https://github.com/Provismet/CombatPlus-Core/blob/1.20/src/main/java/com/provismet/CombatPlusCore/interfaces/DualWeapon.java).

This interface also has an associated [datapack tag](https://github.com/Provismet/CombatPlus-Core/blob/1.20/src/main/resources/data/combat-plus/tags/items/dual_weapon.json): `combat-plus:dual_weapon`.
All items in this tag will be considered dual weapons, though of course only that that implement the interface will have access to the full breadth of features.

## Usage
Dual Weapons are applicable for the `DUAL_WEAPON` enchantment tag. This includes both implenters of the interface and items within the datapack tag.

## Methods
### getOffhandDamage
This value is the damage bonus associated with the weapon when wielded in the offhand.  
This bonus is used as part of [Dual Swords](https://github.com/Provismet/Dual-Swords) and is not used directly by Combat+ Core.

## Vanilla Implementation
- Swords implement the `DualWeapon` interface.