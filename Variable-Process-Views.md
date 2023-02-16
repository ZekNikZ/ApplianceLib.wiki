# Overview
A **Variable Process View** is a custom system which allows you to create an appliance which can change which process can currently be performed on it. For reference, one example of this system in action are the drink dispensers in the _DrinkUp!_ mod. 

There are two things you need to do to enable this system for your custom appliance:

1. Attach the `CVariableProcessContainer` property to your appliance
2. Tell ApplianceLib which processes are variable
3. (optional) Attach the view to your prefab

# 1. Attach the `CVariableProcessContainer` property to your appliance

In the `Properties` property of your `CustomAppliance`, add `CVariableProcessContainer` (part of the `ApplianceLib.Api` namespace), making sure to specify the number of options as `Max` (for example, if you have 4 processes that you swap between, set `Max` to 4). For example:
```cs
public override List<IApplianceProperty> Properties => new()
{
    new CVariableProcessContainer
    {
        Current = 0, // set this to the initial value
        Max = 3 // set this to total number of variable processes
    }
};
```

# 2. Tell ApplianceLib which processes are variable

Next you need to tell ApplianceLib which processes are variable. To do this, make your `CustomAppliance` extend `IVariableProcessAppliance` and implement the `VariableApplianceProcesses` property. For example, here is the how the Tea Dispenser from _DrinkUp!_ implements its variable processes:
```cs
public override List<VariableApplianceProcess> VariableApplianceProcesses => new()
{
    new VariableApplianceProcess
    {
        Items = new ItemList(Refs.Cup.ID, Refs.MilkInCup.ID), // the list of items that these processes can be used on
        Processes = new() // the processes to swap between
        {
            Refs.DispenseBlackTeaApplianceProcess,
            Refs.DispenseMatchaTeaApplianceProcess,
            Refs.DispenseTaroTeaApplianceProcess
        }
    }
};
```
Note: due to technical limitations, there is currently no way for variable processes to be applied to _all_ possible items. For now, you will need to specify each item individually.

# 3. Attach the view to your prefab (optional)
The final step is to attach the `VariableProcessView`. **You only need to do this step if you want to apply an animation or move the hold point when the variable process changes.**

Simply attach and configure a `VariableProcessView` on your prefab. How you do this will look different for your use case, but as an example, here is how I do it in _DrinkUp!_:
```cs
internal class TeaProviderProcessView : VariableProcessView
{
    internal void Setup(GameObject prefab)
    {
        // Set the animator to have your prefab animate when the variable process changes
        Animator = prefab.GetComponent<Animator>();

        // Set the hold points to have the position where items are stored change when the variable process changes
        HoldPointContainer = prefab.GetComponent<HoldPointContainer>();
        HoldPoints = new()
        {
            prefab.GetChildFromPath("TeaDispenser1/HoldPoint1").transform,
            prefab.GetChildFromPath("TeaDispenser2/HoldPoint2").transform,
            prefab.GetChildFromPath("TeaDispenser3/HoldPoint3").transform,
        };
        HoldPointContainer.HoldPoint = HoldPoints.First();
    }
}

protected override void OnRegister(GameDataObject gdo)
{
    //...
    Prefab.AddComponent<HoldPointContainer>();
    var view = Prefab.AddComponent<TeaProviderProcessView>();
    view.Setup(Prefab);
}
```