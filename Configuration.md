## Sample Configuration

    <configSections>
       <sectionGroup name="dbTestMonkey" type="System.Configuration.ConfigurationSectionGroup, System.Configuration">
          <section
             name="global"
             type="DbTestMonkey.Contracts.GlobalConfiguration, DbTestMonkey.Contracts"
             allowLocation="true"
             allowDefinition="Everywhere" />
          <section
              name="sqlServer"
              type="DbTestMonkey.Providers.SqlServer.ProviderConfiguration, DbTestMonkey.Providers.SqlServer"
              allowLocation="true"
              allowDefinition="Everywhere" />
          <section
              name="database"
              type="DbTestMonkey.Contracts.DatabaseConfiguration, DbTestMonkey.Contracts"
              allowLocation="true"
              allowDefinition="Everywhere" />
       </sectionGroup>
    </configSections>
       
    <dbTestMonkey>
        <global
            useParallelInitialisation="true"
            deployDatabasesEachClass="false"
            defaultDbProviderType="DbTestMonkey.Providers.SqlServerProvider, DbTestMonkey.Providers.SqlServer">
        </global>
        <sqlServer 
            isLocalDbInstance="true"
            localDbInstanceName="YourLocalDbInstanceName"
            databaseFileStorePath="..\..\..\DbFileStore">
            <databases>
               <database 
                  databaseName="TestDatabase1" 
                  connectionPropertyName="FirstConnectionFunc"
                  dacpacFilePath="..\..\..\DACPACs\TestDatabase1.dacpac"
                  executePostDeploymentScriptPerTest="false" />
            </databases>
        </sqlServer>
    </dbTestMonkey>

## Configuration Attributes
### Global

_useParallelInitialisation_ - If true then the deployment of databases will occur in parallel for each provider.

_deployDatabasesEachClass_ - If true then database deployment will occur for every test class; if false then every collection (or assembly if classes are not in collections).

_defaultDbProviderType_ - This should be the full name of the type of database provider to use. Currently the only in-built provider is the SqlServerProvider and this will come as default with DbTestMonkey.

### SQL Server Specific
_isLocalDbInstance_ - If true then the LocalDb instance will be set up and started before any database deployment code is executed.

_localDbInstanceName_ - Used in conjunction with isLocalDbInstance to define the name of the LocalDb instance to create/connection to.

_databaseName_ - The name of the database that this configuration block applies to.

_connectionPropertyName_ - This should match the name of the property in your test classes that you wish to target the database.

_dacpacFilePath_ - The relative or absolute path of the DACPAC which contains the schema and scripts related to this database.

_executePostDeploymentScriptPerTest_ - If true then execute the post-deployment script after data has been purged before each test; if false then only execute the post-deployment script after setting the database up each class/collection.

_rapidDeployDacpac_ (Experimental) - If true then attempt to deploy the DACPAC quickly by manually unpacking and executing scripts. This may cause some issues with complex schemas and will force disconnect any active connections to the database each time it is set up. If false then use the standard slow but reliable method of deploying the DACPAC.