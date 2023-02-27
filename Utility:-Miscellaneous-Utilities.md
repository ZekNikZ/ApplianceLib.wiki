**All of the following utilities are documented in the code. Check your IDE for specific details.**

# `ApplianceColorblindLabels`
The `ApplianceColorblindLabels` utility class allows you to easily add colorblind labels to your appliances, similar to ice cream. Example from _DrinkUp!_:
```cs
Refs.TeaProvider.Prefab.GetChildFromPath("TeaDispenser1/ColorblindLabelParent").AddApplianceColorblindLabel("Bl");
Refs.TeaProvider.Prefab.GetChildFromPath("TeaDispenser2/ColorblindLabelParent").AddApplianceColorblindLabel("Ma");
Refs.TeaProvider.Prefab.GetChildFromPath("TeaDispenser3/ColorblindLabelParent").AddApplianceColorblindLabel("T");
```

# `AutomatableAppliances`
The `AutomatableAppliances` utility class allows you to make your appliances automatable using portioners or combiners. If the main use case of your appliance is a single process (or multiple using the variable process system), this can allow you to easily add a form of automation to your mod.

# `CPreventUseWhenEmpty`
The `CPreventUseWhenEmpty` appliance property will prevent players from interacting with an appliance when it's `CItemHolder` is empty. This is useful for blender-like appliances which you don't want to let players turn on unless there is an item stored in it first.

# `DummyItemConversions`
The `DummyItemConversions` utility class allows you to automatically convert dummy items to partially-complete item groups. This allows you to apply a process to an item or item group to turn it into a partially-complete item group. This is useful if you want a process to add an item to an item group instead of just combining the items. As an example, consider how you can put milk into the cup before dispensing boba tea in _DrinkUp!_

# `NotActuallyProviders`
The `NotActuallyProviders` utility class allows you to automatically remove `CItemProvider` appliance properties from custom appliances. This is mainly useful when you want to mark an appliance as a `DedicatedProvider` for an item but don't actually want the appliance to provide the item. Useful in conjunction with `DummyItemConversions` and the variable process system (such as the boba tea dispensers from _DrinkUp!_).