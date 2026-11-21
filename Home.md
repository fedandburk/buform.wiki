Buform is a framework for list-based screens in .NET apps for iOS and Android. Most mobile screens are lists: menus, settings, details, data entry and collections of records. Buform builds all of these screens from one model in shared code, and shows them with native views on each platform.

A screen is a `Form` of groups and items that binds to a target object, as [Structure](Structure) describes. Buform keeps each item and its property of the target in sync in both directions.

```csharp
Form = new Form(this)
{
    new LabeledFormGroup("Account")
    {
        new TextInputFormItem(() => Name) { Label = "Name" },
        new SwitchFormItem(() => IsNotificationsEnabled) { Label = "Notifications" },
    },
    new ListFormGroup<Device, TextFormItem<Device>>(
        device => new TextFormItem<Device>(device) { Formatter = item => item.Name },
        "Devices"
    )
    {
        Source = Devices,
        SelectCommand = OpenDeviceCommand,
        RemoveCommand = RemoveDeviceCommand,
    },
    new LabeledFormGroup
    {
        new ButtonFormItem(SignOutCommand) { Label = "Sign Out", Style = ButtonStyle.Destructive },
    },
};
```

Each platform shows the form with one view.

**iOS**, with a `UITableView`:

```csharp
_source = new FormTableViewSource(TableView) { Form = viewModel.Form };
```

**Android**, with a `FormRecyclerView`:

```csharp
formRecyclerView.Form = viewModel.Form;
```

**.NET MAUI**, with a `FormView`:

```xml
<buform:FormView Form="{Binding Form}" />
```

## Use cases

- **menus and navigation:** rows that run commands and open other screens
- **settings:** switches, pickers, sliders and steppers that change values of the target
- **data entry:** text, date, picker and colour fields with validation
- **collections:** groups that show an observable collection, with selection, swipe to delete, reorder and insert
- **details:** read-only screens that show values of the target
- **mixed screens:** any combination of the above, with custom headers, footers and rows

## Features

- native views: UIKit cells in a table view on iOS, and Material 3 list items in a `RecyclerView` on Android
- works with native .NET for iOS and Android, [.NET MAUI](https://github.com/dotnet/maui) and [MvvmCross](https://github.com/MvvmCross/MvvmCross)
- sync in both directions with the target, through `INotifyPropertyChanged`
- groups and items that you can add, remove, move, show and hide at any time
- read-only mode for a whole screen or a single item
- validation, with support for [FluentValidation](https://github.com/FluentValidation/FluentValidation)
- built-in items for text, text input, multi-line text, switch, button, picker, segments, slider, stepper, colour, date and time
- custom items, custom views for built-in items and custom headers and footers
- system controls and no brand colours, so Liquid Glass on iOS and the Material 3 theme on Android apply
- full trimming and Native AOT

## Requirements

- .NET 11
- iOS 15.0 or later
- Android 8.0 (API level 26) or later
