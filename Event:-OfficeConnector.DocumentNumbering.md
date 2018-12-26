# Arguments:

- `this`
```xml
<Item isNew="1" isTemp="1" type="Method" action="{method_name}">
  <mso_documentFileName>{string}</mso_documentFileName>
  <mso_title>{string}</mso_title>
  <mso_itemtype>{string}</mso_itemtype>
  <mso_classification>{string}</mso_classification>
  <mso_templateId>{string}</mso_templateId>
  <mso_linkItemType>{string}</mso_linkItemType>
  <mso_linkItemId>{id}</mso_linkItemId>
  <mso_linkItemConfigId>{id}</mso_linkItemConfigId>
</Item>
```

# Result

```csharp
this.setProperty("val", "{NEW_VALUE}");
```