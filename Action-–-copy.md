# AML Query

```xml
<!-- SOAP_ACTION = ApplyAML or ApplyItem or CopyItem -->
<Item action='copy'>
</Item>

<!-- SOAP_ACTION = ApplyAML or ApplyItem or CopyItem2 -->
<Item action='copyAsNew'>
</Item>
```

> :information_source: `copy` is used by the UI when copying relationships in the relationships grid. `copyAsIs` and `copyAsNew` are interchangeable and are used by the UI with the `Save As...` menu item.

# Attributes (copy)

|Attribute|Type|Usage|
|--|--|--|
|`do_add`|Boolean|Whether or not to add the item to the database|
|`do_lock`|Boolean|Whether or not to keep the item locked when the operation is complete|

# Pipeline (copy)

<table>
<thead>
  <tr><th>Event</th><th>Context</th><th>Notes</th></tr>
</thead>
<tbody>
  <tr><td>onBeforeVersion</td><td></td><td></td></tr>
  <tr><td>onAfterVersion</td><td><pre>&lt;Item id=&quot;NEW&quot; donor_id=&quot;OLD&quot; action=&quot;add&quot; loaded=&quot;1&quot; levels=&quot;1&quot; isTemp=&quot;1&quot;&gt;
  &lt;property&gt;value&lt;/property&gt;
&lt;/Item&gt;</pre></td><td></td></tr>
</tbody>
</table>

# Attributes (copyAsNew)

|Attribute|Type|Usage|
|--|--|--|
|`lock_related`|Boolean||
|`do_lock`|Boolean|Whether or not to keep the item locked when the operation is complete|
|`useInputProperties`|Boolean||