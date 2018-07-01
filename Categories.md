# ICategories 

This interface implement categories logic for you custom components. It have two main property:

- string Category - Category name
- string Tag - Sub Category(if empty - component def id will be used)

To control how Category work you need CategoryDescriptor for it. You can add it by code using CustomComponents.Control.AddCategory() or add it to Setting sections of mod.json. 

## CategoryDescriptor

Current implemented parameters are(default values describe default behviour for item - no restriction):

* string Name; - same as Category parameter on ComponentDef(IComponent.Category)
* string displayName; - this string will be shown in error messages, if empty Name will be used.
* int MaxEquiped = -1; - maximum of items of same category on mech, if <= 0 - ignored
* int MaxEquipedPerLocation = -1; - maximum items of same category per location
* int MinEquiped = 0; - minimum items of this category in mech. if not enought - mech design cannot be saved and mech cannot be used in battle
* bool AllowMixTags = true; - allow mix different tagged(ICategory.Tag) items of same category on mech.
* bool AutoReplace = false; - auto replace item os same category by droping it on mech when maximum reached(if MaxEquip or MaxEquipPerLocation set). like weapon when hardpoint filled

## Example of Usage

Implement TableTop rule "only one heatsink type per mech"

### Add heatsink category

open mod.json of CustomComponents and add to `"Categories" : []` next definition:
```
{
  "Name": "HeatSink",
  "displayName": "Heat Sink",
  "AllowMixTags" : false	  
}
```

### Add heatsink Definitions

We will use provided with `CustomComponents.CategoryCustomHeatSinkDef` class. It Have CustomType tag "CategoryHeatSink". 

1. Inside your mod folder create some folder, for example "data/heatsink"
2. Add to mod.json  of your mod
```
"Manifest": [
  {
    "Type": "HeatSinkDef",
    "Path": "data/heatsink/"
    "ShouldMergeJSON": false
  }
]	
```
3. Copy `Gear_HeatSink_Generic_Standard.json` and `Gear_HeatSink_Generic_Double.json` from game StreamingAssets/data/heatsink to created on first step folder

4. Add to standard heatsink
```
{
	"CustomType" : "CategoryHeatSink",
	"Category" : "HeatSink",
	"Tag" : "IS-Single",
... rest of definition ...
}
```
5. Add to double
```
{
	"CustomType" : "CategoryHeatSink",
	"Category" : "HeatSink",
	"Tag" : "IS-Double",
... rest of definition ...
}
```
_note: for testing purposes also remove "component_type_lostek" from "ComponentTags", so it will appear in scrimish mechlab and you can check how it work without complete half of storyline_

...and done.

## Error Messages. 

Error Messages can be changed using same CategoryDescriptor class. Current values

* string AddAlreadyEquiped = "{0} already installed on mech" - warning when you put item on mech with MaxEquiped = 1(unique item per mech)
* * {0} - displayName

