It is possible for a directory to store multivalued values in [ranges](https://docs.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/e27b48db-6f82-44cd-9038-2e54f790cc1f).  You can retrieve these ranges by using the RetrieveRanges method.  Only string or byte[] can be used.

```
string dn = "CN=IT Users,CN=Groups,DC=example,DC=com";
IList<string> members;

members = context.RetrieveRanges<string>(dn, "member", 0);
```