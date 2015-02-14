![Status](https://img.shields.io/badge/status-up_to_date-brightgreen.svg?style=flat)

The idea of the Ioc container is, that you can write classes and interfaces like:

```cs
public interface IDatabaseService
{
    void Connect(string connectionString);
}

public class SqlDatabaseService : IDatabaseService
{
    public void Connect(string connectionString)
    {
        // Connect to database.
    }
}
```

### Register type
You can register the `IDatabaseService` and `SqlDatabaseService` as a pair:

```cs
Ioc.Current.RegisterType<IDatabaseService, SqlDatabaseService>();
Ioc.Current.RegisterType(typeof(IDatabaseService), typeof(DatabaseService));
```

In this case, every call to `Resolve<IDatabaseService>()` will create and return a different `SqlDatabaseService`.

### Register as singleton
If you need to store the current instance of an object, you can register it as a singleton.

```cs
Ioc.Current.RegisterAsSingleton<IDatabaseService>(new SqlDatabaseService());
```

When resolved, the same instance will be returned.

### Register as lazy singleton
The lazy singleton will not create the object until the first time `Resolve` is called:

```cs
Ioc.Current.RegisterAsSingleton<IDatabaseService>(() => new SqlDatabaseService());
```

When resolved, the same instance will be returned.

### Resolve
A registered service can be resolved by calling:

```cs
var databaseService = Ioc.Current.Resolve<IDatabaseService>();
```

### Unregister
You can always unregister services, when they are no longer relevant.

```cs
Ioc.Current.Unregister<IDatabaseService>();
Ioc.Current.Unregister(typeof(IDatabaseService));
```

When a service has been unregistered, it will no longer be available.

### Named dependencies
If you need to register multiple services with the same interface, you can give them a name.

```cs
Ioc.Current.RegisterType<IDatabaseService, SqlDatabaseService>("MSSQL");
Ioc.Current.RegisterType<IDatabaseService, MySqlDatabaseService>("MySQL");
```

To resolve the named service just call:

```cs
var service = Ioc.Current.Resolve<IDatabaseService>("MSSQL");
```
