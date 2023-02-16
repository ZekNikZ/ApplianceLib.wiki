## Overview

Included as part of ApplianceLib is the ability for you to limit what items that can be placed on a certain appliance. For example, you could make it so that only apples could be placed on your custom counter or only cookable items could be placed on your custom hob.

There are two things you need to do to enable this system:
1. Attach the `CRestrictedReceiver` property to your appliance
2. Tell ApplianceLib which items are allowed

## 1. Attaching the `CRestrictedReceiver` property to your appliance

First, select an **appliance key**. This is a string value that is designed to identify your appliance. Do note that the fact that this is a `string` opens up the possibility to share the "allowed items" list between multiple appliances.

In the `Properties` property of your `CustomAppliance`, add `CRestrictedReceiver` (part of the `ApplianceLib.Api` namespace), making sure to specify the appliance key. For example:
```cs
public override List<IApplianceProperty> Properties => new()
{
    new CRestrictedReceiver
    {
        ApplianceKey = "Blender"
    }
};
```

## 2. Registering allowed items

There are two ways to register allowed items: by specifying individual items or specifying a process. If you specify a process, all items which have that process will be "allowed." For example, if you specify the "cook" process, all items that can be cooked will be allowed.

To register an item, use one of the following methods (note that this list may be outdated, see the `RestrictedItemTransfers` class in your IDE for more information).
```cs
// Allow an item/item group:
RestrictedItemTransfers.AllowItem(string applianceKey, Item item);
RestrictedItemTransfers.AllowItem(string applianceKey, int itemId);

// Allow all items with a process:
RestrictedItemTransfers.AllowProcess(string applianceKey, Process process);
RestrictedItemTransfers.AllowProcess(string applianceKey, int processId);
```
In addition, you can use the `RestrictedItemTransfers.IsAllowed(string applianceKey, int itemId)` to check if a specific item is allowed.

**Note: you must call these methods before the GameData is built, such as your mod's `PostActivate` or your item's/process' `OnRegister`.** For example, here is how I have the blender's "blend" process set up:
```cs
public class BlendProcess : ModProcess
{
    // ...
    protected override void OnRegister(GameDataObject gdo)
    {
        RestrictedItemTransfers.AllowProcessableItems(RestrictedTransferKeys.Blender, gdo as Process);
    }
}
```