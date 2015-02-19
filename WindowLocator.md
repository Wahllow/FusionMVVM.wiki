![Status](https://img.shields.io/badge/status-up_to_date-brightgreen.svg?style=flat)

The WindowLocator service provides a loosely coupled way, to show and close windows using the ViewModel as its 'Controller'.

### How to use
By registering the WindowLocator service in the `Ioc` container, you can control windows from everywhere. This will create a singleton instance of `IWindowLocator` with your application assembly.

```cs
Ioc.Current.RegisterAsSingleton<IWindowLocator>(new WindowLocator(Assembly.GetEntryAssembly()));
```

### Register windows
```cs
Register<FooViewModel>();
Register(typeof(FooViewModel));
```
```cs
Register<FooViewModel, BarView>();
Register(typeof(FooViewModel), typeof(BarView));
```

This will register `FooView` and `FooViewModel` as a pair.

### Auto register all windows
```cs
RegisterAll();
```

Calling `RegisterAll` will cause all ViewModels with a View, that inherits from either a Window or UserControl, to auto register. By default `RegisterAll` will only look in the given assembly from the constructor.

If you have multiple projects in your solution, maybe a shared library with ViewModels. It is possible to search all referenced assemblies by setting the `includeReferencedAssemblies` parameter to `true`.

```cs
RegisterAll(true);
```

### Show a window
```cs
ShowWindow(new BarViewModel());
ShowWindow(new BarViewModel(), this);
```

This will show a new window with the ViewModel as its DataContext. The second parameter is the owner of the window. `this` refers to the ViewModel (eg. `FooViewModel`) from where the method is called.

A window can also be shown as a dialog window.

```cs
ShowDialogWindow(new BarViewModel());
ShowDialogWindow(new BarViewModel(), this);
```

### Closing a window
```cs
CloseWindow(this);
```

Call the `CloseWindow` method with the instance of the ViewModel, that you want to close. Again, `this` is the ViewModel 'Controller' (eg. `FooViewModel`).

The `CloseWindow` method can also be called from an auto loaded UserControl. This will cause it's parent Window to close.