![Status](https://img.shields.io/badge/status-near_complete-yellow.svg?style=flat)

A command whose sole purpose is to relay its functionality to other objects by invoking delegates.

### Simple command
Define a basic command, that always can be executed like this:

```cs
public RelayCommand SaveCommand { get; private set; }

public FooViewModel()
{
    SaveCommand = new RelayCommand(Save);
}
```

And the `Save` method.

```cs
private void Save()
{
    // Code to be executes...
}
```

To execute the command from the View:

```xaml
<Button Content="Save" Command="{Binding Path=SaveCommand}"/>
```

### Enable/disable command
Define a 'CanExecute' method to disable or enable the command, when it is in an invalid state.

```cs
SaveCommand = new RelayCommand(Save, CanSave);
```

And the `CanSave` method:

```cs
private bool CanSave()
{
    // Return true or false.
}
```

The `CanSave` method is evaluated when `SaveCommand.OnCanExecuteChanged()` is called.