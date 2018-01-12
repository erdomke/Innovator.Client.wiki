Rebuild the keyed names for all of the items in a given table, calling the `GetKeyedName` method as appropriate

# AML Query

```xml
<!-- SOAP_ACTION = RebuildKeyedName -->
<ItemTypes>{Item Type Name}</ItemTypes>
```

> :rotating_light: Be careful. Misspelling the item type name can take down the server.

# Example

```xml
<!-- SOAP_ACTION = RebuildKeyedName -->
<ItemTypes>Part</ItemTypes>
```