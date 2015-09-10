# Configuration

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
            localDbInstanceName="YourLocalDbInstanceName">
            <databases>
               <database 
                  databaseName="TestDatabase1" 
                  connectionPropertyName="FirstConnectionFunc"
                  dacpacFilePath="..\..\..\DACPACs\TestDatabase1.dacpac"
                  executePostDeploymentScriptPerTest="false" />
            </databases>
        </sqlServer>
    </dbTestMonkey>

TODO: Description of configuration elements