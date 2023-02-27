# Overview

The vanilla game provided `CVariableProvider`. This appliance property allows you to make an appliance provide three different items. Currently, it is only used by ice cream in the vanilla game. ApplianceLib provides `CExpandedVariableProvider`, which does the same thing but allows any number of provided items.

# Making it work: `CExpandedVariableProvider`

To make your appliance use the expanded variable provider, attach the `CItemProvider` and `CExpandedVariableProvider` properties to your appliance. Example:

```cs
public override List<IApplianceProperty> Properties => new()
{
    KitchenPropertiesUtils.GetUnlimitedCItemProvider(Refs.Apple.ID),
    new CExpandedVariableProvider {
        Current = 0,                                                                            // the starting index
        Provides = new ItemList(Refs.Apple.ID, Refs.Orange.ID, Refs.Banana.ID, Refs.Tomato.ID)  // the list of items to provide
    }
};
```

# Making it look good: `ExpandedVariableProviderView`

To have your appliance update its `Animator`'s state upon changing the selected item, attach a `ExpandedVariableProviderView` to its prefab. 

The view sets two variables in the animator:
* `ID`: equal to the GDO ID of the currently-selected item
* `Index`: equal to the index of the currently-selected item in the `Provides` list

Example Usage:

```cs
internal class MyExpandedProviderView : ExpandedProviderView
{
    internal void Setup(GameObject prefab)
    {
        // Set the animator to have your prefab animate when the selected item changes
        Animator = prefab.GetComponent<Animator>();
    }
}

protected override void OnRegister(GameDataObject gdo)
{
    //...
    var view = Prefab.AddComponent<MyExpandedProviderView >();
    view.Setup(Prefab);
}
```