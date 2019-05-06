# AML Query

```xml
<!-- SOAP_ACTION = AddItem, ApplyAML, or ApplyItem -->
<Item action='add'>
  <property>value</property>
</Item>
```

# Attributes

|Attribute|Type|Usage|
|--|--|--|
|`do_skipOnAfterAdd`|Boolean|If `1` then don't run `onAfterAdd` server events. Default is `0`|
|`serverEvents`|Boolean|If `0` then disable server events when running the `doGetItem` only.  `onBefore/AfterAdd` events are not disabled. Default is `1`. |

# Examples

You can use the current time in an `add` query using the constant `__now()`.

```xml
<Item action='add'>
  <date_start_act>__now()</date_start_act>
</Item>
```

# Pipeline
<table>
<thead>
  <tr><th>Event</th><th>Context</th><th>Notes</th></tr>
</thead>
<tbody>
  <tr><td>onBeforeAdd</td><td><pre>&lt;Item action='add' id='1234'&gt;
  &lt;property&gt;value&lt;/property&gt;
&lt;/Item&gt;</pre></td><td></td></tr>
  <tr><td><em>Permission Checks<em></td><td></td><td>Permission checks occur after the `onBeforeAdd` methods in case the classification is modified which impacts CanAdd permissions.</td></tr>
  <tr><td>GetKeyedName</td><td><pre>&lt;Item id='1234'&gt;
  &lt;!-- All property data** --&gt;
&lt;/Item&gt;</pre></td><td></td></tr>
  <tr><td>Life Cycle</td><td></td><td>No methods are called, but this is when the state is associated with the item.</td></tr>
  <tr><td><a href="/erdomke/Innovator.Client/wiki/Action-–-Get">onGet</a></td><td></td><td>Only called if there are one or more onAfterAdd v1 methods</td></tr>
  <tr><td>onAfterAdd (v1)</td><td><pre>&lt;Item id='1234'&gt;
  &lt;!-- All property data --&gt;
&lt;/Item&gt;</pre></td><td><pre>OnAfterAddEventArgs {
  IdList = {"1234"}, 
  TypeId = "A1B2", 
  Id = "1234" 
}</pre> Version 1 methods are called once per Item ID</td></tr>
  <tr><td>onAfterAdd (v2)</td><td><pre>&lt;Item/&gt;</pre></td><td><pre>OnAfterAddEventArgs {
  IdList = {"1234"}, 
  TypeId = "A1B2", 
  Id = "1234" 
}</pre> Version 2 methods are only called once per request.</td></tr>
  <tr><td>Workflow Set Up</td><td></td><td>Same methods called as with voting except that OnActivate is called for the start state</td></tr>.
  <tr><td><a href="/erdomke/Innovator.Client/wiki/Action-–-Get">onGet</a></td><td></td><td>Can be suppressed by adding the attribute doGetItem='0' to the AML request</td></tr>
</tbody>
</table>