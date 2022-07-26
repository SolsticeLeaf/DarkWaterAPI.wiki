DarkWaterAPI provides an easier way to create a connection to Postgresql. To do this, you need to make a class that inherits from Postgresql. JOOQ is used to communicate with Postgresql

```java
public class TestSQL extends Postgresql {

    public TestSQL(DarkWaterJavaPlugin plugin) throws Exception {
        super(plugin);
    }

    @Override
    public void createDataBases(DSLContext context) {
        context.createTableIfNotExists(Players.PLAYERS)
                .columns(Players.PLAYERS.ID)
                .columns(Players.PLAYERS.UUID)
                .columns(Players.PLAYERS.NAME)
                .columns(Players.PLAYERS.VALUE)
                .primaryKey(Players.PLAYERS.ID)
                .execute();
        // Create the necessary table with fields (ID (master key), UUID, Name, Value)
    }

    @Override
    public Connection registerConnection(SQLConnectionSettings settings) throws Exception {
        DriverManager.registerDriver(new Driver()); // Register the org.postgresql.Driver
        return DriverManager.getConnection(getURL(settings) + settings.getDbName(), getProperties(settings));
        // Create a connection
    }
}
```

By default, the data is taken from the pg.host, pg.port, pg.dbname, pg.login, pg.password lines in the plugin config (the main thing is not to forget to add them to the config). If necessary, you can override the getSettings method in the same Postgresql-derived class.

```java
@Override
public SQLConnectionSettings getSettings(DarkWaterJavaPlugin plugin) {
        YamlFile config = plugin.getConfiguration();
        return new SQLConnectionSettings()
                          .setHost(config.getString(Config.PG_HOST))
                          .setPort(config.getString(Config.PG_PORT))
                          .setDbName(config.getString(Config.PG_DBNAME))
                          .setLogin(config.getString(Config.PG_LOGIN))
                          .setPassword(config.getString(Config.PG_PASSWORD))
                          .setURLDriver("postgresql");
}
```

It remains only to call this class and do something with it.

```java
public final class TestPlugin extends DarkWaterJavaPlugin {

   private TestSQL sql;

    @Override
    public void onStart() throws Exception {
        sql = new TestSQL(this);
        sql.getContext() // And perform some action using JOOQ
    }

    @Override
    public void onStop() throws Exception {
        new SQLCloseConnection(sql.getConnection()); // Closing the connection to Postgresql
    }

}

```

