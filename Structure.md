## Terms

- `Target`: the object that the form reads and writes, usually a view model
- `Form`: one screen, which links the target to the UI and holds the groups
- `Group`: a section of the screen, which holds the items
- `List group`: a group that creates one item for each element of a collection
- `Item`: one row, which binds to one property or command of the target
- `Option`: one value that a picker or a segments item shows
- `Cell`: the iOS view of an item
- `View holder`: the Android view of an item
- `Header` and `Footer`: the views above and below a group
- `Group handler`: the platform code that controls selection and editing in a group

## Form

The form is an `ObservableCollection` of groups, and a group is a collection of items. A [collection initializer](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/object-and-collection-initializers#collection-initializers) builds the whole screen in one expression:

```csharp
Form = new Form(this)
{
    new LabeledFormGroup("Connection")
    {
        new TextInputFormItem(() => Server) { Label = "Server" },
        new SwitchFormItem(() => IsAnonymous)
        {
            Label = "Anonymous",
            ValueChangedCallback = (form, value) => form[() => Password]!.IsVisible = !value,
        },
        new TextInputFormItem(() => Password) { Label = "Password", IsSecure = true },
    },
    new LabeledFormGroup
    {
        new ButtonFormItem(ConnectCommand) { Label = "Connect", Style = ButtonStyle.Done },
    },
};
```

An item can bind only to a property that the target declares. If the target does not declare the property, the form throws when it initializes the item.

## Changes

The UI shows all changes to the form at once, with animation by default:

- the form has the methods of `ObservableCollection` for groups: `Add`, `Insert`, `Remove`, `RemoveAt`, `Move` and `Clear`
- a group has `Add`, `Insert`, `Remove`, `Move` and `Clear` for items
- a group has `IsVisible`, which shows or hides the group with its header and footer
- an item has `IsVisible`, which shows or hides the item

The indices of the form methods count all groups, hidden groups included. The indices of the group methods count all items of the group, hidden items included.

`Form.VisibleGroups` lists the groups that the UI shows, in the order of the form.

A list with an empty state uses two groups: the list group and a group with the state item. The screen shows one of the two groups with `IsVisible`.

In a native iOS form, `RowAnimation` of `FormTableViewSource` sets the animation of inserted and deleted rows and sections, `Automatic` by default. With `None`, the table shows changes without animation. On Android, the item animator of the `RecyclerView` controls the animation.

## Item access

The form finds an item by the property that the item binds to, so the screen code does not have to keep references to its items:

- `Form.GetItem<TextInputFormItem>(() => Server)` returns the item as its type
- `Form.GetItem(() => Server)` and `Form[() => Server]` return the item as `IFormItem`
- `Form.GetItem(nameof(Server))` and `Form[nameof(Server)]` find the item by the property name

Each method returns `null` when the form has no item for the property. The form finds hidden items and the items of hidden groups too.

## Read-only mode

`Form.IsReadOnly` makes the whole screen read-only, hidden items, items of hidden groups and items added later included. `IsReadOnly` on an item makes only that item read-only.

An item is read-only when its own `IsReadOnly` or `Form.IsReadOnly` is `true`. The form does not change the value that is set on an item, so each item returns to its own state when `Form.IsReadOnly` becomes `false`.

## Value changes

- `ValueChangedCallback` on an item runs when the value of that item changes, and receives the form and the new value
- `Form.ValueChanged` occurs when the value of any item changes, and gives the property name of the item

## Lifetime

A form disposes its groups when it is disposed, and a group disposes an item when the item leaves the group. The screen disposes its form when the screen closes.

