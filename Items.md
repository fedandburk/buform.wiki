## Text Item

`TextFormItem` shows a value that the user cannot edit. With a label, the row shows the label at the start and the value at the end:

```csharp
new TextFormItem<DateTime>(() => model.Date)
{
  Label = "Date",
  Formatter = value => value.ToLongDateString()
}
```

Without a label, or with an empty label, the row shows only the value:

```csharp
new TextFormItem<string>(() => model.Text)
```

A long value wraps.

## Text Input Item

`TextInputFormItem` can handle single-line user input and optionally display a placeholder or a label:

```csharp
new TextInputFormItem(() => model.Text)
{
  Label = "Label",
  Placeholder = "Placeholder",
  InputType = TextInputType.Default
}
```

In a case, when the target property type is not a simple string, a value converter needs to be specified:

```csharp
new TextInputFormItem<int?>(
  () => model.Number,
  text => int.TryParse(text, out var number) ? number : null
)
{
  Label = "Label",
  Placeholder = "Placeholder",
  InputType = TextInputType.Number
}
```

This item also supports different text input types and displays an appropriate keyboard:

```csharp
enum TextInputType
{
  Default,
  NumberAndPunctuation,
  Number,
  Decimal,
  Phone,
  Url,
  EmailAddress
}
```

|iOS|Android|
|--|--|
![Text%20iOS](https://user-images.githubusercontent.com/4447833/231847318-37831b84-e4dd-44a0-a40a-c7d65d62b5c2.png)|

## Switch Item

`SwitchFormItem` takes a `bool` value and displays a switch:

```csharp
new SwitchFormItem(() => model.IsEnabled)
{
  Label = "Label"
}
```

|iOS|Android|
|--|--|
![Switch%20iOS](https://user-images.githubusercontent.com/4447833/231847412-a1407430-a67f-4999-b929-4c4637050007.png)|

## Button Item

`ButtonFormItem` takes an `ICommand` and displays a plain button. The button is disabled while `CanExecute` of the command is `false`, and it follows `CanExecuteChanged`.

```csharp
new ButtonFormItem(Command)
{
  Label = "Label",
  Style = ButtonStyle.Default
}
```

`Style` sets the look of the button:

```csharp
enum ButtonStyle
{
  Default,
  Done,
  Destructive
}
```

`IsBusy` shows that the operation of the button is in progress. While it is `true`, the row shows a spinner at its end, and the button is disabled. The app sets the property:

```csharp
item.IsBusy = true;

try
{
  await ConnectAsync();
}
finally
{
  item.IsBusy = false;
}
```

|iOS|Android|
|--|--|
![Button%20iOS](https://user-images.githubusercontent.com/4447833/231847491-aea96d5a-4b22-4b1c-91d1-09761202adb9.png)

## Segments Item

`SegmentsFormItem` provides an ability to select a single value from a provided set of possible values.

```csharp
new SegmentsFormItem(
  () => Type
  "FTP",
  "FTP-SSL",
  "WebDAW"
)
```

In a case, when the target property type is not a simple string, a value formatter needs to be specified:

```csharp
new SegmentsFormItem<ConnectionType>(
  () => Type,
  new ConnectionTypeFormatter(),
  ConnectionType.Ftp,
  ConnectionType.FtpSsl,
  ConnectionType.WebDav
)
```

|iOS|Android|
|--|--|
![Segments%20Item%20iOS](https://user-images.githubusercontent.com/4447833/231847585-9cb58168-066d-4594-9e7f-9da9ba5a6900.png)|
