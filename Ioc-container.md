## Registration and Resolution
The idea of the Ioc container is, that you can write classes and interfaces like:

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

### Register type
You can register the `IDatabaseService` and `SqlDatabaseService` as a pair:

    Ioc.Current.RegisterType<IDatabaseService, SqlDatabaseService>();

In this case, every call to `Resolve<IDatabaseService>()` will create and return a different `SqlDatabaseService`.

### Register as singleton
If you need to store the current instance of an object, you can register it as a singleton.

    Ioc.Current.RegisterAsSingleton<IDatabaseService>(new SqlDatabaseService());

When resolved, the same instance will be returned.
