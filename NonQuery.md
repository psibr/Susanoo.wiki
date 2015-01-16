##Defining a NonQuery command.
NonQuery commands or simply commands are the simplest to define so we will cover them first. 
*A complete example is available at the bottom of this page.*


####DatabaseManager
The first step is to build a database manager. Susanoo's __CommandManager__ has a helper method to make this a uniform process.

```CSharp
using(var databaseManager = CommandManager.BuildDatabaseManager("ConnectionString"))
{
}
```
*Remember when building a new DatabaseManager to always use the ```using``` keyword so that resources are cleaned up when you are done with it.*


___

####DefineCommand

Next we need to tell Susanoo what SQL command to execute. We do this be build a __CommandExpression__ using the CommandManager.DefineCommand method which takes 2 parameters, the first is the CommandText and the second is the ```System.Data.CommandType``` enum which controls how ADO.NET sends the command to your SQL environment (Text or StoredProcedure). 

```CSharp
CommandManager.DefineCommand(@"UPDATE dbo.SomeTable 
          SET SomeColumn = 'New Value'
          WHERE Id = @Id", System.Data.CommandType.Text);
```

At this point we could also change how Susanoo treats the command in a few different ways, but for now we are just going to wrap the command up into something we can execute, what Susanoo calls a __CommandProcessor__.
We do this by calling .Realize on our __CommandExpression__.

```CSharp
CommandManager.DefineCommand(@"UPDATE dbo.SomeTable 
          SET SomeColumn = 'New Value'
          WHERE Id = @Id", System.Data.CommandType.Text)
    .Realize();
```
*We now have an executable ADO.NET command that we could save to a variable and use elsewhere or use it immediately, the latter which is what we will do now.*

___

####Execute
To execute a command we need to call one of the available Execute methods on our __CommandProcessor__ we just built, for this example we will use ExecuteNonQuery. All Execute methods share the same 3 parameters:

- An instance of the DatabaseManager class
- *[Optional] An anonymous OR strongly typed object with properties matching DbParameters needed for executing*
- *[Optional] An array of DbParameters you want to include for the command. (Useful for output parameters.)*

For this example we will use an anonymous object and let Susanoo build our DbParameters for us. This is known as our __Filter__.

#####Complete Example
```CSharp
using(var databaseManager = CommandManager.BuildDatabaseManager("ConnectionString"))
{
    int resultCode = CommandManager.DefineCommand(
        @"UPDATE dbo.SomeTable 
          SET SomeColumn = 'New Value'
          WHERE Id = @Id", CommandType.Text)
        .Realize()
        .ExecuteNonQuery(databaseManager, new { Id = 5 });
}
```
*NonQuery commands can return an ```int``` code as the result of the command, but 0 is the default and typically indicates success which will work fine for us.*
