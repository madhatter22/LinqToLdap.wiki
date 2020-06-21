![](https://github.com/madhatter22/LinqToLdap/blob/feature/net-standard/linqtoldap_logo_small.png)

LINQ to LDAP is built on top of [System.DirectoryServices.Protocols](https://docs.microsoft.com/en-us/dotnet/api/system.directoryservices.protocols?view=dotnet-plat-ext-3.1).
* [Mapping](Mapping)
* [Configuration](Configuration)
* [Directory Context](Directory-Context)
* [Ldap Connection extensions](LdapConnection-Extensions)
* [Querying](Querying)
* [Directory Modifications](Directory-Modifications)

## Lifetime Management
The LdapConfiguration class is designed to be a singleton.  You should configure it once and then store it with your IoC container of choice or call the UseStaticStorage method.  I don't recommend using DirectoryContext as a singleton, but it is possible depending on your usage scenario.  There may be limitations to how long a connection to your LDAP server can be maintained.
#### Thread-safety
LdapConfiguration is only thread safe after it has been configured.  DirectoryContext can be used across threads, but the underlying LdapConnection is [not guaranteed to be thread safe](http://msdn.microsoft.com/en-us/library/system.directoryservices.protocols.ldapconnection%28v=vs.110%29.aspx) so proceed with caution.
#### Disposal
Calling dispose is not explicitly required for DirectoryContext.  Both it and the LdapConnection from S.DS.P have a finalizer that will get called when the garbage collector runs.  However, depending on your connection factory and usage scenario, you may run out of connections to your LDAP server.
#### Unit-of-work
LDAP currently does **NOT** support transactions so there is no way to wrap modifications in a unit-of-work.