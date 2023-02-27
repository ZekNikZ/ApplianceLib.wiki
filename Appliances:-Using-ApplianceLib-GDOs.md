ApplianceLib GDOs can be referenced by using KitchenLib's `GDOUtils.GetCustomGameDataObject()` or `GDOUtils.GetCastedGDO<>()`. Both of these take `modName` and `name` parameters. In both cases, the mod name is `"ApplianceLib"`. The names of each GDO can be found below:

| Group | Type | GDO | Name |
| - | - | - | - |
| Blender | Appliance | Blender | `BlenderAppliance` |
| Blender | Item | Blender Cup | `BlenderCup` |
| Blender | Process | Blending | `BlendProcess` |
| Mixing Bowl | Appliance | Mixing Bowl Counter | `MixingBowlSource` |
| Mixing Bowl | Item | Mixing Bowl | `MixingBowl` |

These names are guaranteed to be stable across ApplianceLib releases (i.e., they won't change until the end of time).

Example Usage:
```cs
Item mixingBowl = (Item)(GDOUtils.GetCustomGameDataObject("AppplianceLib", "MixingBowl")?.GameDataObject);
Appliance blender = GDOUtils.GetCastedGDO<Appliance>("ApplianceLib", "BlenderAppliance");
```