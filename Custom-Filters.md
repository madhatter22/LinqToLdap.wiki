I realize that I can't support every possible method of querying so I provide two ways for you to specify your own filters.  There's the Filter class and FilterWith method.  You can also use the overload of Where, but it only calls FilterWith under the covers.  FilterWith is like any other Where clause so it can be chained with other conditions. Remember that each chained Where and FilterWith is equivalent to saying "Condition 1 AND Condition 2 AND Condition 3, etc.":

```
var filterWith = context.Query<User>()
    .FilterWith("&(givenname=John)(sn=Doe)")
    .Select(u => u)
    .ToList();
 
var filterWith = context.Query<User>()
    .Where(u => u.Title == "Unknown")
    .FilterWith("&(givenname=John)(sn=Doe)");

var filterWith = context.Query<User>()
    .Where("title=Unknown")
    .Where("&(givenname=John)(sn=Doe)");
```
```
var query = context.Query<User>()
    .Where(u => u.FirstName == "John" && Filter.Equal(u, "sn", "Doe"));
 
var query = context.Query<User>()
    .Where(u => u.FirstName != "John" && !Filter.EqualAny(u, "sn", new [] {"Doe", "Smith"}));
```
The Filter class has the following methods:

* Equal
* Approximately
* StartsWith
* EndsWith
* Like
* GreaterThanOrEqual
* GreaterThan
* LessThanOrEqual
* LessThan
* EqualAny
* EqualAnything
* MatchingRule
