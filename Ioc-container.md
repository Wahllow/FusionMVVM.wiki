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

    RegisterType<IDatabaseService, SqlDatabaseService>();

In this case, every call to `Resolve<IDatabaseService>()` will create and return a different `SqlDatabaseService`.