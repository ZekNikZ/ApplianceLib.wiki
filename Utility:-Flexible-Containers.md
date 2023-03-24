# Overview
A **flexible container** is a custom property that you can apply to an appliance to make it capable of storing more than one item _of different types_ at the same time. 

There are a few things you need to do to enable this property for your custom appliance:

1. Attach the `CFlexibleContainer` property to your appliance
2. Attach a `FlexibleContainerView` to your appliance's prefab
3. (optional) Attach the `CAppliesProcessToFlexible` property to your appliance

# 1. Attach the `CFlexibleContainer` property to your appliance

In the `Properties` property of your `CustomAppliance`, add `CFlexibleContainer` (part of the `ApplianceLib.Api` namespace). For example:
```cs
public override List<IApplianceProperty> Properties => new()
{
    new CFlexibleContainer
    {
        Maximum = 4, // set this to the maximum amount of items the appliance can hold
    }
};
```

# 2. Attach a `FlexibleContainerView` to your appliance's prefab

Next, you need to attach the `FlexibleContainerView` to your prefab. This will allow you to display each different item that is stored.

Simply attach and configure a `FlexibleContainerView` on your prefab. How you do this will look different for your use case, but as an example, here is an example:
```cs
protected override void OnRegister(Appliance appliance)
{
    //...
    var view = Prefab.AddComponent<FlexibleContainerView>();

    // Set the hold points to the transforms that mark the position where items are stored
    view.Transforms = new()
    {
        prefab.GetChild("HoldPoint1").transform, // first item
        prefab.GetChild("HoldPoint2").transform, // second item
        prefab.GetChild("HoldPoint3").transform, // etc.
    };
}
```

There is also a `FlexibleColorableContainerView`, used for the dishwasher, to change the color of some renderers in addition to displaying the stored items. See the dishwasher properties for more information.

# 3. (optional) Attach the `CAppliesProcessToFlexible` property to your appliance

If you want to be able to apply processes to the items stored in your flexible container appliance, also add the `CAppliesProcessToFlexible` property. There are a few ways that you can configure this:

```cs
new CAppliesProcessToFlexible { // CTakesDuration mode
    MinimumItems = 0,                                      // minimum count of items that are present in order for the processes to start
    ProcessType = FlexibleProcessType.UseTakesDurationTime // use the duration in the attached CTakesDuration component as the duration
}

new CAppliesProcessToFlexible { // Additive mode
    MinimumItems = 0,                           // minimum count of items that are present in order for the processes to start
    ProcessType = FlexibleProcessType.Additive, // the duration of the process is determined by adding all of the durations of each item together
    ProcessTimeMultiplier = 1,                  // the multiplier to apply to individual item durations
    MinimumProcessTime = 0                      // the minimum process time
}

new CAppliesProcessToFlexible { // Additive mode
    MinimumItems = 0,                          // minimum count of items that are present in order for the processes to start
    ProcessType = FlexibleProcessType.Average, // the duration of the process is determined by averaging all of the durations of each item together
    ProcessTimeMultiplier = 1,                 // the multiplier to apply to individual item durations
    MinimumProcessTime = 0                     // the minimum process time
}
```