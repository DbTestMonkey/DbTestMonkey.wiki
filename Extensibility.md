DbTestMonkey has the ability to add custom database providers or test framework weavers that may extend the base functionality. If you end up making a functioning extension for DbTestMonkey, consider creating a pull request to contribute your hard work back into the community.

### Custom Database Providers

You may create a custom [IDatabaseProvider](https://github.com/DbTestMonkey/DbTestMonkey/blob/master/src/DbTestMonkey.Contracts/IDatabaseProvider.cs) implementing class which can then be set up at the default provider in configuration, or may be passed into the UsesDatabasesAttribute.

### Custom DbTestMonkey Weavers

You are also able to create custom Fody assemblies which inject DbTestMonkey functionality into alternate test frameworks or other custom code. This is a far more complex task and requires some knowledge of Mono Cecil and weaving IL. If game then refer to the [IL Weaving](https://github.com/DbTestMonkey/DbTestMonkey/wiki/IL-Weaving) wiki page for inspiration.

