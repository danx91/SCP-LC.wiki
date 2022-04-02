# Adding new classes
In this chapter you will learn how to add playable classes. In gamemode base classes are located in file `modules/sh_base_classes.lua`. You can edit this file, but this can be done anywhere in lua.
## Registering class/support group
Class group is a set of classes. Usually one group corresponds to one team, but there is no rule. **ALL** class groups are spawned at the beggining of the round! If you want to add new Guard class, you don't have to (and you shouldn't) create new group! Support groups work in the same way, but when there is time to spawn support, one group is selected and then spawned.
### Class group
```lua
AddClassGroup( name, weight, spawn )
```
***WARNING:** This has to be used inside `RegisterClassGroups` hook in order to work propperly!*

**Realm:** SHARED

**Arguments:**
- **name** --- *Unique* ID of group
- **weight** --- Spawn weight of group
- **spawn** --- Table of vectors
### Support group
```lua
AddSupportGroup( name, weight, spawn, max, callback, spawnrule )
```
***WARNING:** This has to be used inside `RegisterClassGroups` hook in order to work propperly!*

**Realm:** SHARED

**Arguments:**
- **name** --- *Unique* ID of group
- **weight** --- Spawn weight of group
- **spawn** --- Table of vectors
- **max** --- Maximum players that can be spawned (-1 = use `slc_support_amount` convar)
- **callback** --- Called when this group is spawned
- **spawnrule** --- Called when this group is about to be spawned. Return `false` to suppress, `true` to allow
### Default groups:
List of default groups:
1. `classd` -- *weight: 48*
2. `sci` -- *weight: 21*
3. `mtf` -- *weight: 30*

List of default support groups:
1. `mtf_ntf` -- *weight: 70*
2. `mtf_alpha` -- *weight: 10*
3. `ci` -- *weight: 25*

## Registering class
```lua
RegisterClass( name, group, model, data, support )
```
**Realm:** SHARED

**Arguments:**
- **name** --- *Unique* ID of class
- **group** --- ID of group
