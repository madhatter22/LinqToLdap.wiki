Mappings are stored by this class.  It is a property on [LDAP Configuration](Configuration) and some of its functionality is exposed on that class, but it can be shared among multiple configurations.  It uses a [concurrent dictionary](http://msdn.microsoft.com/en-us/library/dd287191.aspx) internally. You can also store and change multiple mappings at runtime by calling ChangeMapper with a custom key. The default mapper is always stored with an empty string for the key.

```
IDrectoryMapper mapper = new DirectoryMapper();

mapper.Map(new AutoClassMap<User>(), "naming context");
mapper.Map(new AttributeClassMap<Role>());
mapper.Map(new ServerMap(), "override mapped naming context");
mapper.Map(new EmailServerMap());
mapper.Map(new WebServerMap());
mapper.AddMappingsFrom("OtherMappings.dll");

//change to new mapper from the default and give it the explicit instance
ldapConfiguration.ChangeMapper("alternate mapper", mapper);

//change back to default
ldapConfiguration.ChangeMapper("")
     .AddMappingsFrom("DefaultMappings.dll");

//return to the alternate
ldapConfiguration.ChangeMapper("alternate mapper");
```
#### **Auto Mapping**
Querying for an unmapped class (with attributes or without) will cause it to be auto mapped.  This is done with AutoClassMap or AttributeClassMap.  You can optionally specify how auto mapping will be done (using your own implementations of AutoClassMap or AttributeClassMap).

```
var mapper = new DirectoryMapper();

mapper.AutoMapWith(type =>
{
    var mapType = typeof(AutoClassMap<>).MakeGenericType(type);

    return (IClassMap)Activator.CreateInstance(mapType);
});

mapper.AttributeMapWith(type =>
{
    var mapType = typeof(AttributeClassMap<>).MakeGenericType(type);

    return (IClassMap)Activator.CreateInstance(mapType);
});
```