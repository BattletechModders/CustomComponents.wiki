# TagRestrictions

**TagRestrictions** - a way to add restriction on components or 'mechs. It can be used to forbid usage of incompatible modules(like MASC with TSM) or require modules to use simultaneously(like ECM and Stealh Armor)

## Parameters

TR settings located in main settings file - CustomComponents/settings.json. under TagRestriction sections
```
"TagRestrictions" : []
```
each TR have this options
```
public string Tag; // custom tag
public string[] RequiredTags; // tags, which require all to be present in modules or chasis or fit will be invalidated
public string[] RequiredAnyTags; // tags which require at least one to be present
public string[] IncompatibleTags; // tags, which invalidate fit if present
```

## Examples

### Supercharger and masc are mutually exclusive but supercharger works with tsm

declare tags in settings:
```
"TagRestrictions" : [
  {
    "Tag" : "tr_tsm",
    "IncompatibleTags" : [ "tr_masc" ]
  },
  {
    "Tag" : "tr_masc",
    "IncompatibleTags" : [ "tr_tsm", "tr_supercharger" ]
  },
  {
    "Tag" : "tr_supercharger",
    "IncompatibleTags" : [ "tr_masc" ]
  },
]
```
and add this tags to ComponentsTags.Items sections of module

### Stealth Armor require ECMSuite to work
```
"TagRestrictions" : [
  {
    "Tag" : "tr_stealth_armor",
    "RequiredTags" : [ "tr_ecm_suite" ]
  },
]
```
ECM itself dont have restriction so not needed to declare there. but still need to add tag "tr_ecm_suite" to it. 

## Addtitional settings

`public bool TagRestrictionDropValidateRequiredTags = false;` - validate RequiredTags on drop module in mechlab. Disabled by default, can cause deadlock cose you cannot drop both required item in same time
`public bool TagRestrictionDropValidateIncompatibleTags = true;` - validate IncompatibleTags on drop. Enabled by default
