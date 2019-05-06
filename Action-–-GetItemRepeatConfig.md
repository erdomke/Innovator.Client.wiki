# AML Query

Get recursive tree (e.g. BOM)

```xml
<!-- SOAP_ACTION = ApplyAML or ApplyItem -->
<Item type="Part" select="item_number" action="GetItemRepeatConfig" id="{your part ID}">
  <Relationships>
    <Item type="Part BOM" select="related_id,quantity" repeatProp='related_id' repeatTimes='10'/>
  </Relationships>
</Item>
```