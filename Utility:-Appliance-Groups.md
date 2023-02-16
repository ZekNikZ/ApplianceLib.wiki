## Overview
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

### Adding a process to every appliance in a group