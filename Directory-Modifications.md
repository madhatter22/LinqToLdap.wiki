Certain attributes should not be considered modifiable when adding / updating an entry.  Marking a property as ReadOnly when mapping solves this problem.  Each directory may have its own set of read only / store generated attributes, but the common name of the entry should always be marked as Read Only. This attribute is part of the distinguished name so changing it requires a separate command.

## Add
Adding an entry can be accomplished either with a mapped class or the DirectoryAttributes class.  To add an entry you must specify an objectClass.  For mapped classes it must be done at mapping.  For DirectoryAttributes it can be done before adding the entry.

#### **Mapped Class**
```
var role = new Role();
role.Member = new Collection<string>();
role.Member.Add("CN=Test User,CN=Users,DC=example,DC=com");
role.DistinguishedName = 
     "CN=Test Role,CN=Roles,DC=example,DC=com";

//will assume there is a mapped object class or object category.  
//If there isn't one then the directory will most likely throw an exception, 
//but each server may behave differently.
var added = _context.Add(role);

```
#### **Directory Attributes**
```
var attributes = 
     new DirectoryAttributes("CN=Test Role,CN=Roles,DC=example,DC=com");
attributes.Set("member", 
     new []() { "CN=Test User,CN=Users,DC=example,DC=com" });
attributes.Set("objectclass", "group");

var added = context.Add(attributes);

```

## Update
Updating an entry can be accomplished either with a mapped class or the DirectoryAttributes class.

#### **Mapped**
Mapped classes can optionally implement IDirectoryObject or subclass DirectoryObjectBase.  This introduces support for self tracking serializable entries.  If you bypass using the interface or the superclass every updateable property (not read only, distinguished name, or store generated) will be considered for update.

```
var role = context.Query<Role>()
     .Single(r => r.CommonName == "Test Role");

role.Member.Remove("CN=Test User,CN=Users,DC=example,DC=com");

context.Update(role);
```
#### **Directory Attributes**
```
var role = context.Query("DC=example,DC=com")
     .Single(da => Filter.Equal(da, "cn", "Test Role"));

var members = new List<string>(role.GetStrings("member"));
members.Remove("CN=Test User,CN=Users,DC=example,DC=com");

role.Set("member", members);

context.Update(role);
```

## Delete
Delete operations only require a distinguished name.  You can also optionally pass in a TreeDeleteControl.

```
context.Delete("CN=Users,DC=example,DC=com", new TreeDeleteControl());
```

## Rename Entry

Renaming an entry is done by using a ModifyDN operation.  Because the common name makes up part of the distinguished name, it cannot be updated like a normal attribute.  This operation will affect any entries below it as well.

#### **Rename a Single Entry**
```
string currentDn = "CN=Test User,CN=Users,DC=example,DC=com";

string newName = "Fake User";

string newDn = context.RenameEntry(currentDn, newName);
// newDn now equals "CN=Fake User,CN=Users,DC=example,DC=com"

User user = context.GetByDN<User>(newDn);
```
#### **Rename a Container**
```
string currentDn = "CN=Users,DC=example,DC=com";

string newName = "Fake Users";

string newDn = context.RenameEntry(currentDn, newName);
// newDn now equals "CN=Fake Users,DC=example,DC=com"

List<User> users = context.Query<User>(namingContext: newDn).ToList();
```

## Move Entry

Moving an entry is done by using a ModifyDN operation.  Because the distinguished name is the unique identifier for an entry in the directory, it cannot be updated like a normal attribute.  This operation will affect any entries below it as well.  An error will occur if you try to move an entry to a location that is not a [container](http://www.rlmueller.net/LDAP_Binding.htm).

#### **Move a Single Entry**
```
string currentDn = "CN=Test User,CN=Users,DC=example,DC=com";

string newLocation = "CN=Test Users,DC=example,DC=com";

string newDn = context.MoveEntry(currentDn, newLocation);
// newDn equals "CN=Test User,CN=Test Users,DC=example,DC=com"

User user = context.GetByDN<User>(newDn);
```
#### **Move a Container**
```
string currentDn = "CN=Test Users,DC=example,DC=com";

string newLocation = "CN=Users,DC=example,DC=com";

string newDn = context.MoveEntry(currentDn, newLocation);
// newDn equals "CN=Test Users,CN=Users,DC=example,DC=com"

List<User> users = context.Query<User>(namingContext: newDn).ToList();
```

## Add Attribute / Delete Attribute
Every object class within the directory has a set of required and optional attributes.  You can add or remove optinal attributes from any entry using this method. You are also able to add or remove individual values from multi-valued attributes.

```
string userDn = "CN=Test User,CN=Users,DC=example,DC=com";

context.AddAttribute(userDn, "PreferredName", "Fake User");
context.DeleteAttribute(userDn, "PreferredName");

string groupDn = "CN=Test Group,CN=Groups,DC=example,DC=com";

//add and remove the user from the group's members.
context.AddAttribute(groupDn, "member", userDn);
context.DeleteAttribute(groupDn, "member", userDn);

//can also be accomplished via LdapConnection extensions:
connection.Update(
     new DirectoryAttributes(userDn)
          .AddModification("Fake User".ToDirectoryModification("PreferredName", DirectoryAttributeOperation.Add))
    );
connection.Update(
     new DirectoryAttributes(userDn)
          .AddModification(default(object).ToDirectoryModification("PreferredName", DirectoryAttributeOperation.Delete))
    );

connection.Update(
     new DirectoryAttributes(groupDn)
          .AddModification(userDn.ToDirectoryModification("member", DirectoryAttributeOperation.Add))
    );
connection.Update(
     new DirectoryAttributes(groupDn)
          .AddModification(userDn.ToDirectoryModification("member", DirectoryAttributeOperation.Delete))
    );
```

## Event Listeners
There are 3 interfaces that allow you to subscribe to Add, Update, and Delete events.  Each interface has a Notify method that takes a generic ListenerArgs parameter.  The ListenerArgs object has a reference to the entry being modified (can be either a mapped object or DirectoryAttributes), the LdapConnection that will send the request, and the DirectoryRequest (AddRequest, ModifyRequest, or DeleteRequest).  The DirectoryRequest will not have any of the attribute values added since you may want to perform validation beforehand.

```
public class EventListener : IPreAddEventListener,
                             IPreDeleteEventListener,
                             IPreUpdateEventListener
{
     public void Notify(ListenerArgs<object, AddRequest> args)
     {
          object entry = args.Entry;

          LdapConnection connection = args.Connection;

          AddRequest request = args.Request;

          //additional code
     }

     public void Notify(ListenerArgs<object, DeleteRequest> args)
     {
          string entry = args.Entry;

          LdapConnection connection = args.Connection;

          DeleteRequest request = args.Request;

          //additional code
     }

     public void Notify(ListenerArgs<object, ModifyRequest> args)
     {
          object entry = args.Entry;

          LdapConnection connection = args.Connection;

          ModifyRequest request = args.Request;

          //additional code
     }
}
```
Using your listener(s) can be done by either registering them with a [LdapConfiguration](Configuration) or by passing them as an argument to a LdapConnection extension methods.

```
var config = new LdapConfiguration();
config.RegisterListener(new EventListener());

var connection = new LdapConnection("myserver");
connection.Add(new DirectoryAttributes("dn"), listeners: new [] {new EventListener()});
```