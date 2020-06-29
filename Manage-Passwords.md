## Active Directory

Changing passwords must be done over a secure connection. The default TLS port for active directory is 636.

#### Change password
```
using (var connection = new LdapConnection("localhost:636"))
{
    IDirectoryAttributes user = connection.Query("CN=Employees,DC=Northwind,DC=local")
        .Select("distinguishedname")
        .FirstOrDefault(_ => Filter.Equal(_, "cn", "TestUser2", true))

    var currentPassword = GetPasswordData("current pass");
    var newPassword = GetPasswordData("new pass");

    user.AddModification(
        currentPassword.ToDirectoryModification("unicodePwd", DirectoryAttributeOperation.Delete)
    );
    user.AddModification(
        newPassword.ToDirectoryModification("unicodePwd", DirectoryAttributeOperation.Add)
    );

    connection.Update(user);
}

private static byte[] GetPasswordData(string password)
{
    var formattedPassword = string.Format("\"{0}\"", password);
    return Encoding.Unicode.GetBytes(formattedPassword);
}
```
#### Reset password
```
using (var connection = new LdapConnection("localhost:636"))
{
    IDirectoryAttributes user = connection.Query("CN=Employees,DC=Northwind,DC=local")
        .Select("distinguishedname")
        .FirstOrDefault(_ => Filter.Equal(_, "cn", "TestUser2", true))

    var newPassword = GetPasswordData("new pass");

    user.Set("unicodePwd", newPassword);

    connection.Update(user);
}

private static byte[] GetPasswordData(string password)
{
    var formattedPassword = string.Format("\"{0}\"", password);
    return Encoding.Unicode.GetBytes(formattedPassword);
}
```