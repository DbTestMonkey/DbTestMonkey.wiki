An important part of obscuring complex database test code from you is ensuring you don't have to write it! DbTestMonkey utilizes the [Fody](https://github.com/Fody/Fody) weavers NuGet package to perform this weaving.

### Sample XUnit Fact (Pre-Weave):

    public class DataRepository_ImportSomeData_Tests
    {
        [Connection]
        public Func<IDbConnection> DbConnectionFactoryDelegate { get; set; }
        
        [Fact]
        public void When_some_data_is_imported_then_some_things_should_happen()
        {
            // Arrange.
            var dataRepository = new DataRepository(DbConnectionFactoryDelegate);
            
            var myPoco = new SomePoco
            {
               ArbitraryNumber = 1
            };
            
            // Act.
            dataRepository.InsertDataz(myPoco);
            
            // Assert.
            using (var connection = DbConnectionFactoryDelegate())
            using (var command = connection.CreateCommand())
            {
                var retrievedPocos = connection.GetList<SomePoco>();
                
                retrievedPocos.Single().ArbitraryNumber.Should().Be(1);
            }
        }
    }

### Sample XUnit Fact (Post-Weave):

    [Collection("56938805-47D3-447D-ADF1-CFAC0466B775")]
    public class DataRepository_ImportSomeData_Tests : IDisposable
    {
        public DataRepository_ImportSomeData_Tests(
           ITestOutputHelper outputHelper, 
           ClassDatabaseFixture classFixture, 
           CollectionDatabaseFixture collectionFixture)
        {
            classFixture.LogAction = new Action<string>(outputHelper.WriteLine);
            classFixture.ClassType = this.GetType();
            
            collectionFixture.LogAction = new Action<string>(outputHelper.WriteLine);
            collectionFixture.ClassType = this.GetType();
            
            DbController.BeforeTest(this, MethodBase.GetCurrentMethod(), new Action<string>(outputHelper.WriteLine));
        }
        
        [Connection]
        public Func<IDbConnection> DbConnectionFactoryDelegate { get; set; }
        
        public void Dispose()
        {
            try
            {
            }
            finally
            {
               DbController.AfterTest(MethodBase.GetCurrentMethod());
            }
        }
        
        [Fact]
        public void When_some_data_is_imported_then_some_things_should_happen()
        {
            // Arrange.
            var dataRepository = new DataRepository(DbConnectionFactoryDelegate);
            
            var myPoco = new SomePoco
            {
               ArbitraryNumber = 1
            };
            
            // Act.
            dataRepository.InsertDataz(myPoco);
            
            // Assert.
            using (var connection = DbConnectionFactoryDelegate())
            using (var command = connection.CreateCommand())
            {
                var retrievedPocos = connection.GetList<SomePoco>();
                
                retrievedPocos.Single().ArbitraryNumber.Should().Be(1);
            }
        }
    }