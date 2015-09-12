DbTestMonkey is an open source integration test library designed to handle all the behind the scenes complexity of testing against databases.

Currently supported database providers:

* SQL Server 2012 and above.

Currently supported test frameworks:

* [XUnit](https://github.com/xunit/xunit)

DbTestMonkey relies heavily on the [Fody](https://github.com/Fody/Fody) weavers NuGet package which coupled with the [Mono.Cecil](http://www.mono-project.com/docs/tools+libraries/libraries/Mono.Cecil/) library, allows DbTestMonkey to weave your tests with database setup/teardown code.

# DbTestMonkey Key Goals
* Automated population of connection properties in test classes.
* Automated deployment of database schema and scripts to a test database instance.
* Extensibility and ability to work with multiple database providers and test frameworks.
* Flexibility and configurability.

# Contents

* [Getting Started](https://github.com/DbTestMonkey/DbTestMonkey/wiki/Getting-Started)
* [Configuration](https://github.com/DbTestMonkey/DbTestMonkey/wiki/Configuration)
* [DbTestMonkey Attributes](https://github.com/DbTestMonkey/DbTestMonkey/wiki/DbTestMonkey-Attributes)
* [IL Weaving](https://github.com/DbTestMonkey/DbTestMonkey/wiki/IL-Weaving)
