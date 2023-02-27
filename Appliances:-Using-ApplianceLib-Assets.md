There are two ways to use the assets from ApplianceLib: grabbing them from this Git repository and using them in your own asset bundle or by using the ApplianceLib API. This wiki page will cover the latter.

# Using ApplianceLib Materials

The string names of all of the materials in ApplianceLib can be found `MaterialReferences` (in the `ApplianceLib.Api` namespace). You can then use these strings as arguments to the KitchenLib `Material MaterialUtils.GetCustomMaterial(string materialName)`.

# Using ApplianceLib Models

Several models from ApplianceLib can be easily added to your own prefabs using `PrefabBuilder` (in the `ApplianceLib.Api` namespace). This class contains many helper methods (most of which are also extension methods) to attach certain models to your prefabs. Here are some examples:
```
prefab.AttachMixingBowl() - adds the model for the mixing bowl to your prefab
prefab.AttachBlenderCup() - adds the model for the blender cup to your prefab
prefab.AttachDrinkCup(CupType type, Material liquidMaterial = null) - adds the model for a drink cup to your prefab
etc.
```

Some of these methods (such as `AttachDrinkCup`) take arguments allowing you to customize the model in some way, but all of them attach the model as a default-position child of the specified `parent` `GameObject`. I recommend calling these methods using your prefab's root `GameObject` as the parent, for consistency with other models. However, you can also make the parent be a child `GameObject` of your prefab.