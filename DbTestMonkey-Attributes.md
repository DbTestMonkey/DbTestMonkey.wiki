There are currently two DbTestMonkey specific attributes which exist in the DbTestMonkey.Contracts NuGet package. These are used to mark your test classes as eligible for weaving DbTestMonkey code in at compile time.

# UsesDatabasesAttribute

This attribute is designed to decorate the entire class in which you wish DbTestMonkey to act upon.
If no constructor arguments are passed into the constructor then it will fall back to using the DefaultDbProviderType defined in your app.config file.

You may alternatively pass in a type of [IDatabaseProvider](https://github.com/DbTestMonkey/DbTestMonkey/blob/master/src/DbTestMonkey.Contracts/IDatabaseProvider.cs) to override the database provider that should be used within the class.

**Note:** This data provider is ignored if you have set _deployDatabasesEachClass_ to false in the configuration.

If a provider is specified to the attribute constructor, you may also specify zero or more database names which will be included in the list of databases to be set up before all the tests.

In the future it will be possible to decorate your class with multiple UsesDatabases attributes to have multiple types of databases set up simultaneously. This is not currently supported however and only one attribute may be used for decoration.

# ConnectionAttribute

This attribute should be placed on any properties inside your test class that you wish to be populated before tests are run.

Currently supported property types are:
* IDbConnection - An open database connection ready to be used for polling the specified database.
* Func<IDbConnection> - A factory for producing an open database connection.
* string - A connection string which may be used for constructing connections to the target database.


The database for which each property will target depends on two key factors:
### Constructor Argument

You may specify the name of the database you wish to connect to with the property by passing a string in as a constructor argument. This will take precedence over any configured mappings in the app.config file.

### Configuration

If no constructor arguments are passed to the ConnectionAttribute then the app.config configuration will be inspected to see if any database elements have a _connectionPropertyName_ that makes the name of the property.

In either case the property will be populated with the correct type before any code in the test is executed.