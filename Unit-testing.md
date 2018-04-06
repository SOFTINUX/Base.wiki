# xUnit and using database
Tests use xUnit, and for simplicity, a copy of example database.
To run tests, you have to create the initial database in web application, seed it (for example using the REST API to create roles, users, permissions, then go to Chinook administration page and click on the button to fill Chinook data).
Then copy basedb.sqlite from `/WebApplication` to `/Tests/Artefacts`.

Each time you run one or several tests, the database is copied from `/Tests/Artefacts/basedb.sqlite` to `/Tests/WorkDir/basedb_tests.sqlite` and this database is used.

# ExtCore context

We use the standard xUnit way to create a tests shared context (see in `BaseTest.Util.DatabaseFixture`) but we have to configure the Entity Framework db context, which database provider to use... and this is visible in `BaseTest.TestContext`.

The relevant dlls should be added as reference to the unit test project, else you'll miss for example an `IRepository` implementation.