## Basics
Omnitech is clan techonolgy, that allow quick refit 'mech to any weapon configuration in field. Basicly 'mech have a fixed equipment(most of internals) and quick acess pod space for weapon or additional equipment. With new "FixedEquipment" feature it can be implemented in game with cc.

## How to 
At first add fixed(preinstalled) equipment to mech. Open ChassisDef and under FixedEquipment section add all fixed equipment like this
```
	"FixedEquipment": [{
			"ComponentDefID": "Gear_Actuator_Prototype_Sword_5K",
			"ComponentDefType": "Upgrade",
			"DamageLevel": "Functional",
			"GUID": null,
			"HardpointSlot": -1,
			"IsFixed": true,
			"MountedLocation": "RightArm",
			"SimGameUID": "",
			"hasPrefabName": false,
			"prefabName": null
		}
	],
```
Then add "cc_omnitech"(configurable) to chassis tags
```
	"ChassisTags": {
		"items": [
		"cc_omnitech"
		],
```
This change time of all install work orders

## Parameters

`"OmniTechFlag" = "cc_omnitech"` - flag for omnitech chassis

`"OmniTechCostBySize" = false` - calculate install time by size of module. formula is `Size / 2 * base_cost`. 
 
`"OmniTechInstallCost" = 1` - base install cose in tech points

