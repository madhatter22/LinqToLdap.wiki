Everthing that can be accomplished using a [DirectoryContext](Directory-Context) object can also be accomplished using the [LdapConnection](https://docs.microsoft.com/en-us/dotnet/api/system.directoryservices.protocols.ldapconnection?view=dotnet-plat-ext-3.1) object directly.
```
using (var connection = new LdapConnection("localhost:389"))
{
    var user = connection.Query("naming context")
        .Select("cn", "displayname")
        .FirstOrDefault(_ => Filter.Equal(_, "cn", "Test User", true));

    connection.GetByDN("distinguished name");

    connection.Add(
        new DirectoryAttributes("distinguished name")
            .Set("title", "my title")
            .Set("givenname", "John")
            .Set("sn", "Doe")
    );

    connection.Update(
        new DirectoryAttributes("distinguished name")
            .Set("title", "new title")
    );

    connection.Delete("distinguished name");

    connection.ListServerAttributes();

    connection.MoveEntry("current dn", "new container");

    connection.RenameEntry("current dn", "new cn");

    connection.RetrieveRanges<string>("distinguished name", "attribute name");
}
```