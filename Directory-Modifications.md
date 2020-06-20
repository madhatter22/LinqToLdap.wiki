Certain attributes should not be considered modifiable when adding / updating an entry.  Marking a property as ReadOnly when mapping solves this problem.  Each directory may have its own set of read only / store generated attributes, but the common name of the entry should always be marked as Read Only. This attribute is part of the distinguished name so changing it requires a separate command.  See [Move Entry](Move-Entry) and [Rename Entry](Rename-Entry).

* [Handling Read Only](Read-Only)
* [Add](Add)
* [Update](Update)
* [Delete](Delete)
* [Rename Entry](Rename-Entry)
* [Move Entry](Move-Entry)
* [Add Attribute](Add-Attribute)
* [Delete Attribute](Delete-Attribute)
* [Event Listeners](Event-Listeners)