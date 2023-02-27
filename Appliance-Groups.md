# Overview
**Appliance Groups** are groupings of appliances (duh) with certain shared properties. Generally, the follow the established groups of vanilla appliances. The `ApplianceGroups` class lets you easily perform actions on every appliance of a certain group at once.

As of writing, the current appliance groups are:
* `AllCounters` - All surfaces that can be used like a counter.
* `NormalCounters` - All surfaces that can be used like a counter at normal speed.
* `FastCounters` - All surfaces that can be used like a counter at an increased speed.
* `Mixers` - All mixers.
* `Hobs` - All hobs.
* `Sinks` - All sinks.
* `AllTables` - All tables, including coffee tables. See also `ServableTables`.
* `ServableTables` - All tables that customers can order food from. See also `AllTables`.
* `Bins` - All bins.

# Adding a process to every appliance in a group

**Note: the API methods discussed in this section must be called before `BuildGameDataEvent`. I recommend calling them in your mod's `OnPostActivate` or your GDO's `OnRegister`**

Use the `ApplianceGroups.AddProcessToGroup(ApplianceGroup group, Appliance.ApplianceProcesses process)` method to add an appliance process to every appliance in the specified group. This is most useful for adding a process to the counter-like appliances (tray stand, oil counter, etc.).

# Modifying appliance groups

If you make a custom appliance and wish to add it to one of the groups above, use the `ApplianceGroups.AddApplianceToGroup(ApplianceGroup group, Appliance appliance)` method.

To get all of the appliances in a group, use the `ApplianceGroups.GetAppliancesInGroup(ApplianceGroup group)` method.