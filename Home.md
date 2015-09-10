DbTestMonkey is an open source integration test library designed to handle all the behind the scenes complexity of testing against databases.

Currently supported database providers:

* SQL Server 2012 and above.

Currently supported test frameworks:

* [XUnit](https://github.com/xunit/xunit)

DbTestMonkey relies heavily on the [Fody](https://github.com/Fody/Fody) weavers NuGet package which coupled with the [Mono.Cecil](http://www.mono-project.com/docs/tools+libraries/libraries/Mono.Cecil/) library, allows DbTestMonkey to weave your tests with database setup/teardown code.


# Contents

* [IL Weaving](https://github.com/DbTestMonkey/DbTestMonkey/wiki/IL-Weaving)
* [Configuration](https://github.com/DbTestMonkey/DbTestMonkey/wiki/Configuration)