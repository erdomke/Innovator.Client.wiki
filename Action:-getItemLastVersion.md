Given the GUID of an Item where `is_current="0"`, this action will get the current generation of the item

# AML Query

```xml
<!-- SOAP_ACTION = GetItemLastVersion, ApplyAML, or ApplyItem -->
<Item type='{ItemType}' action='getItemLastVersion' id='{Old generation ID}'></Item>
```