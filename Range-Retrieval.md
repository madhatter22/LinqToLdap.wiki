It is possible for a directory to store multivalued values in [ranges](http://msdn.microsoft.com/en-us/library/cc223242%28PROT.10%29.aspx).  You can retrieve these ranges by using the RetrieveRanges method.  Only string or byte[] can be used.

```
string dn = "CN=IT Users,CN=Groups,DC=example,DC=com";
IList<string> members;

members = context.RetrieveRanges<string>(dn, "member", 0);
```