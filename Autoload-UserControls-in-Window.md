![Status](https://img.shields.io/badge/status-near_complete-yellow.svg?style=flat)

FusionMVVM has a loosely coupled way to autoload UserControls in Windows. All you need to do, is to create a property with the DataContext of type `ViewModelBase` in your Window's ViewModel. And then add a ContentControl in the Window. To make it all work, both the property and ContentControl must have the same name. If not, the autoloading will not work.

In the examples below, you can see a small setup and the final result.

The Window's ViewModel:

```cs
public BarViewModel BarDataContext { get; private set; }
```

And in the XAML on the Window:

```xaml
<ContentControl Name="BarDataContext"/>
```

Now create a UserControl called `BarView` and it's ViewModel `BarViewModel`. The final XAML, will look like the example below at runtime.

```xaml
<ContentControl Name="BarDataContext" DataContext="{Binding Path=BarDataContext}">
    <view:BarView/>
</ContentControl>
```
