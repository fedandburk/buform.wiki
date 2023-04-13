## Validation mechanism

Developers can implement validation by themselves by subclassing `Form` class and implementing the following methods: `PerformValidation`, `PerformForcedValidation` and `ResetValidation`. First two methods should call `SetValidationErrors` to display the errors, and the last one should call `ResetValidationErrors`.

Validation performed each time the user input changes and during the form initialization.

Each form item have a `ValidationErrorMessage` property that contains a validation error if the input is invalid. The whole form validity can be checked using `IsValid` property. Note, this property is a “live” property and can be observed by subscribing to `PropertyChanged` event of a form.

## FluentValidation integration

The recommended way is to use [FluentValidation](https://github.com/FluentValidation/FluentValidation), there is a special package **Buform.FluentValidation** that provides a custom `Form` implementation that takes `IValidator`.

For instance, for a view model:

```csharp
class FormViewModel : MvxViewModel
{
  public string? Server { get; set; }
  public int? Port { get; set; }
}
```

And a validator:

```csharp
class FormViewModelValidator : AbstractValidator<FormViewModel>
{
  public ConnectViewModelValidator()
  {
    RuleFor(item => item.Server).NotEmpty();
    RuleFor(item => item.Port).NotEmpty().GreaterThan(0);
  }
}
```

The validatable form can be created this way:

```csharp
Form = new Form<FormViewModel>(this, new FormViewModelValidator())
{
  /* Other groups and items */
}
```