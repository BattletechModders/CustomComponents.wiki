Categories and Defaults handling changed alot in v2.0. There are "shortlist" of changes to adapt old category and defaults files

# Category Custom
* Have one new parameter - "Weight" (default 1) which can be used to override "size" of item in category (for example if category accept 3 items in location it can be three items with Weight=1 or one item with Weight=3 or combination of two items with Weight=2 and Weight=1
* Parameter "Tag" have default value `"*"` which ignored in AllowMixTags=false categories(i.e. such category will Accept "Tag1" and `"*"` or "Tag2" and `"*"` combinations but not "Tag1" and "Tag2")
so all variants of category custom will look like
```
"Category" : [ 
  { "CategoryID" : "c1" },
  { "CategoryID" : "c2", "Tag" : "tag1" }
  { "CategoryID" : "c3", "Weight" : 2 }
  { "CategoryID" : "c4", "Weight" : 2, "Tag" : "ctag1" }
]
```

# Category Descriptor
Two main changes
* MaxEqiped/MinEquiped/MaxEquipedPerLocation replaced with new flex Limits. 
* Limits can be defined for unit type via CCCategory custom ressource for UnitType or ChassisCategory custom for single mech, this allow use of different limits for units(for example normal mech have 2 leg actuators in legs, quad 4 in legs and arms and vehicle should have any leg actuator at all, but have own separete categories like tracks, wheels or rotor that not present on mech)

##Limit Declaration
Default Values(which basicly dont limit anything):
```{ "Location" : "All", "Min" : 0, "Max" : -1 }```
To forbid item category on mech this can be used:
```{ "Location" : "All", "Max" : 0 }```
Location are ChassisLocations enum and can be single location, preset multilocation(like Torso) or comma separeted list of values (like `LeftArm, LeftTorso`)

With combination of AllowedLocations property on component and new [[AllowedLocations]] custom this allow made very flex settings

For example set of limits that allow max 3 items in torso, but not more then 1 item in each side torso (so allowed combinations will be 1-2-0 or 1-1-1 or 0-3-0 but not 2-1-0)
```
{ "Location" : "Torso", "Max" : 3 }
{ "Location" : "RightTorso", "Max" : 1 }
{ "Location" : "LeftTorso", "Max" : 1 }
```
**NOTE:** this not limit items in other locations, so for example you can install any ammount of this items in leg or arm. This should be limited by "AllowedLocations" : "Torso" on component json; 

