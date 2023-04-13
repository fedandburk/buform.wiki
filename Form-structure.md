## General

Basically, the form is a subclass of `ObservableCollection` containing other `ObservableCollection`-based groups, so the initialization can be done using a [collection initializer](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/object-and-collection-initializers#collection-initializers):

```csharp
Form = new Form(target: this)
{
  new TextFormGroup
  {
    new ButtonFormItem(() => ACommand)
    {
      Label = "Button A"
    }
  },
  new TextFormGroup
  {
    new ButtonFormItem(() => BCommand)
    {
      Label = "Button B"
    }
  }
};
```

The form supports all the methods from `ObservableCollection` to manipulate groups and items: `Add`, `Remove`, `RemoveAt`, `Clear`, `Reset` and `Move`.

All the changes will be dynamically and nicely reflected on the UI.

## Getting a particular item from a form

To avoid storing references for created form items, items can be accessed right from the form by calling following methods and indexers:

- `Form.GetItem<ButtonFormItem>(() => ACommand)`
- `Form.GetItem(() => ACommand)`
- `Form[() => ACommand]`