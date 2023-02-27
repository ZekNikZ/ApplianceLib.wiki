## Reference by ID
ApplianceLib GDOs can be referenced by using KitchenLib's `GDOUtils.GetCustomGameDataObject()` or `GDOUtils.GetCastedGDO<>()`. Both of these take `modName` and `name` parameters. In both cases, the mod name is `"ApplianceLib"`. The IDs of each GDO can be found in the `ApplianceLibGDOs.Ids` class.

These names are guaranteed to be stable across ApplianceLib releases (i.e., they won't change until the end of time).

Example Usage:
```cs
Item mixingBowl = (Item)(GDOUtils.GetCustomGameDataObject("AppplianceLib", ApplianceLibGDOs.Ids.MixingBowl)?.GameDataObject);
Appliance blender = GDOUtils.GetCastedGDO<Appliance>("ApplianceLib", ApplianceLibGDOs.Ids.BlenderAppliance);
```

## Reference by GDO Reference
ApplianceLib GDOs can be referenced via the `ApplianceLibGDOs.Refs` class. `Refs` provides dynamic properties which return the actual GDOs at runtime.

Example Usage:
```cs
Item mixingBowl = ApplianceLibGDOs.Refs.MixingBowl;
Appliance blender = ApplianceLibGDOs.Refs.Blender;
```