# Overview

Included as part of ApplianceLib is the ability for you to limit what items that can be split (portioned) on certain appliances. For example, you could make it so that only pizza could be portioned on your custom counter or prevent bread from being portioned on anything except certain appliances.

There are two things you need to do to enable this system:
1. Attach the `CRestrictedSplitter` property to your appliance
2. Tell ApplianceLib which items are allowed (or not allowed)

# 1. Attaching the `CRestrictedSplitter` property to your appliance

First, select an **appliance key**. This is a string value that is designed to identify your appliance. Do note that the fact that this is a `string` opens up the possibility to share the "allowed items" list between multiple appliances.

In the `Properties` property of your `CustomAppliance`, add `CRestrictedSplitter` (part of the `ApplianceLib.Api` namespace), making sure to specify the appliance key. For example:
```cs
public override List<IApplianceProperty> Properties => new()
{
    new CRestrictedReceiver
    {
        ApplianceKey = "Blender",
        PreventOtherSplitting = false // if this is true, then your custom appliance will allow ONLY 
                                      // the "allowed" items to be split (making the system a whitelist)
    }
};
```

# 2. Registering allowed items

To register an item to be allowed to be split on an appliance, use one of the following methods (note that this list may be outdated, see the `RestrictedItemSplits` class in your IDE for more information).
```cs
// Allow an item/item group:
RestrictedItemSplits.AllowItem(string applianceKey, Item item);
RestrictedItemSplits.AllowItem(string applianceKey, int itemId);
```
In addition, you can use the `RestrictedItemSplits.IsAllowed(string applianceKey, int itemId)` to check if a specific item is allowed.

**Note: you must call these methods before the GameData is built, such as your mod's `OnPostActivate` or your item's/process' `OnRegister`.**

# 3. Blacklisting items

To prevent an item from being split on anything _except_ a custom appliance, use one of the following methods (note that this list may be outdated, see the `RestrictedItemSplits` class in your IDE for more information).
```cs
// Allow an item/item group:
RestrictedItemSplits.BlacklistItem(Item item);
RestrictedItemSplits.BlacklistItem(int itemId);
```
In addition, you can use the `RestrictedItemSplits.IsBlacklisted(int itemId)` to check if a specific item is blacklisted.

**Note: you must call these methods before the GameData is built, such as your mod's `OnPostActivate` or your item's/process' `OnRegister`.**