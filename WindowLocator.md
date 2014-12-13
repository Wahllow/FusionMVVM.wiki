The WindowLocator service provides a loosely coupled way, to show and close windows using the ViewModel as its 'Controller'.

### Register windows
    Register<FooViewModel>();
    Register(typeof(FooViewModel));

This will register `FooView` and `FooViewModel` as a pair.

### Auto register all windows
    RegisterAll();

This simple method will find all ViewModels and register all windows, with a matching name.

### Show a window
    ShowWindow(new BarViewModel());
    ShowWindow(new BarViewModel(), this);

This will show a new window with the ViewModel as its DataContext. The second parameter is the owner of the window. `this` refers to the ViewModel (eg. `FooViewModel`) from where the method is called.

A window can also be shown as a dialog window.

    ShowDialogWindow(new BarViewModel());
    ShowDialogWindow(new BarViewModel(), this);

### Closing a window
    CloseWindow(this);

Call the `CloseWindow` method with the instance of the ViewModel, that you want to close. Again, `this` is the ViewModel 'Controller' (eg. `FooViewModel`).