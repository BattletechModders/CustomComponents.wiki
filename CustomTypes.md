# Prebuilded CustomTypes to use with JSON-Only mods.

## Usage

To use CustomComponents at first you need add it to DependOn sections of mod.json, like `"DependsOn": ["CustomComponents"]`
Then to convert default component to Custom you need add `"CustomType" : "TypeNameHere"` to its definition and all required additional parameters based on its type.

## Type Naming

### By Component

There are redefined 5 components to use(gave have some additional, but they have special uses, so i dont touch it)
- Weapon
- AmmunitionBox
- JumpJet
- HeatSink
- Upgrade

### Custom Prefix

- Color - component change color in inventory and salvage list, _but it is still imposible for shop list._ Avaliable values is [[UIColor]]. Must have "Color" json parameter
- Category - component use [[Category|Categories]] behaviour. Must have "CategoryID" parameter, and can have "Tag" parameter
- ColorCategory - implement both

### Name

to get name just combine Prefix and Type(both casesensivity)
So if you want change color for your jumpjets use ColorJumpJet, for Heat Sink with category - CategoryHeatSink.



