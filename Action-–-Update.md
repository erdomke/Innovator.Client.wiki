# AML Query

```xml
<!-- SOAP_ACTION = UpdateItem, ApplyAML, or ApplyItem -->
<Item action='update' where='criteria'>
  <property>new_value</property>
</Item>
```
# Attributes

|Attribute|Type|Usage|
|--|--|--|
|`version`|Boolean|If `0` then don't version an Item on update. Default is `1`, which is version the Item (if it's a versionable Item) on update.|
|`serverEvents`|Boolean|If `0` then disable the server events improving performance. Default is `1`. Only `Update` events are disabled, `Lock` events can be executed if using `Edit`.|

[All AML Attributes](/erdomke/Innovator.Client/wiki/Item-Attributes#used-with-actionupdate--edit)

# Pipeline
<table>
<thead>
  <tr><th>Event</th><th>Context</th><th>Notes</th></tr>
</thead>
<tbody>
  <tr><td>onBeforeUpdate</td><td><pre>&lt;Item action='update' id='1234'&gt;
  &lt;property&gt;value&lt;/property&gt;
&lt;/Item&gt;</pre></td><td><pre>OnBeforeUpdateEventArgs{
  IdList = {"1234", "5678"}, 
  Id = "1234" 
}</pre> Called once per Item ID impacted</td></tr>
  <tr><td>GetKeyedName</td><td><pre>&lt;Item id='1234'&gt;
  &lt;!-- All property data** --&gt;
&lt;/Item&gt;</pre></td><td>Called once per Item ID impacted</td></tr>
  <tr><td><a href="/erdomke/Innovator.Client/wiki/Action-–-Get">onGet</a></td><td></td><td>Only called if there are one or more onAfterUpdate v1 methods</td></tr>
  <tr><td>onAfterUpdate (v1)</td><td><pre>&lt;Item id='1234'&gt;
  &lt;!-- All property data --&gt;
&lt;/Item&gt;</pre></td><td>Version 1 methods are called once per Item ID</td></tr>
  <tr><td>onAfterUpdate (v2)</td><td><pre>&lt;Item/&gt;</pre></td><td>Version 2 methods are only called once per request.</td></tr>
  <tr><td><a href="/erdomke/Innovator.Client/wiki/Action-–-Get">onGet</a></td><td></td><td>Can be suppressed by adding the attribute doGetItem='0' to the AML request</td></tr>
</tbody>
</table>