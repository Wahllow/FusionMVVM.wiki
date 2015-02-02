![Status](https://img.shields.io/badge/status-work_in_progress-red.svg?style=flat)

FusionMVVM supports autoloading of UserControls in Windows. This makes it easy to create subview, and control them from it's master view.

Property in `FooViewModel`:

```cs
public BarViewModel BarViewModel { get; private set; }
```

The `ControlControl` in `FooViewModel`:

```xaml
<ContentControl Name="BarViewModel"/>
```

The property and ContentControl names _must_ be the same, otherwise the subview will not be autoloaded.