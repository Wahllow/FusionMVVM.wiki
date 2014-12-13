A command whose sole purpose is to relay its functionality to other objects by invoking delegates.

### Simple command
Define a basic command, that always can be executed like this:

    public RelayCommand SaveCommand { get; private set; }

    public FooViewModel()
    {
        SaveCommand = new RelayCommand(Save);
    }

And the `Save` method.

    private void Save()
    {
        // Code to be executes...
    }

To execute the command from the View:

    <Button Content="Save" Command="{Binding Path=SaveCommand}"/>

### Enable/disable command
Define a 'CanExecute' method to disable or enable the command, when it is in an invalid state.

    SaveCommand = new RelayCommand(Save, CanSave);

And the `CanSave` method:

    private bool CanSave()
    {
        // Return true or false.
    }

The `CanSave` method is evaluated when `SaveCommand.OnCanExecuteChanged()` is called.