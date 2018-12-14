# AML Query

```xml
<!-- SOAP_ACTION = EditItem, ApplyAML, or ApplyItem -->
<Item action='edit' type='' id=''>
  <property>value</property>
</Item>
```

# Attributes

|Attribute|Type|Usage|
|--|--|--|
|`version`|Boolean|If `0` then don't version an Item on update. Default is `1`, which is version the Item (if it's a versionable Item) on update.|
|`serverEvents`|Boolean|If `0` then disable the server events improving performance. Default is `1`. Only `Update` events are disabled, `Lock` events can be executed if using `Edit`.|
|`unlock`|Boolean|If `1`, then unlock the item after the update.|

# Pipeline

When editing an automatically versioning item in Aras 9.3 (followed by a save/unlock/close), the pipeline appears to be

<table>
<thead>
  <tr><th>Event</th><th>Context</th><th>Notes</th></tr>
</thead>
<tbody>
  <tr><td>onBeforeLock</td><td><pre>&lt;Item action='lock' id='OLD'&gt;
  &lt;property&gt;value&lt;/property&gt;
&lt;/Item&gt;</pre></td><td>Context = old version</td></tr>
  <tr><td>onAfterLock</td><td><pre>&lt;Item action='lock' id='OLD'&gt;
  &lt;property&gt;value&lt;/property&gt;
&lt;/Item&gt;</pre></td><td>Context = old version</td></tr>
  <tr><td>onBeforeVersion</td><td><pre>&lt;Item action='version' id='OLD' loadedPartialy="0" 
  isDirty="1" LastModifiedOn="1389988191000" 
  doGetItem="1" version_do_unlock="0"&gt;
  &lt;property&gt;new user values&lt;/property&gt;
&lt;/Item&gt;</pre></td><td>Context = old version metadata with new version user data</td></tr>
  <tr><td>onAfterVersion</td><td><pre>&lt;Item action='version' id='OLD'&gt;
  &lt;property&gt;new user values&lt;/property&gt;
&lt;/Item&gt;</pre></td><td>Context = old version</td></tr>
  <tr><td>onBeforeUpdate</td><td><pre>&lt;Item id='NEW'&gt;
  &lt;property&gt;new user values&lt;/property&gt;
&lt;/Item&gt;</pre></td><td>Context = new version</td></tr>
  <tr><td>GetKeyedName</td><td><pre>&lt;Item id='NEW'&gt;
  &lt;property&gt;new user values&lt;/property&gt;
&lt;/Item&gt;</pre></td><td>Context = new version</td></tr>
  <tr><td>onAfterUpdate</td><td><pre>&lt;Item id='NEW'&gt;
  &lt;property&gt;new user values&lt;/property&gt;
&lt;/Item&gt;</pre></td><td>Context = new version</td></tr>
  <tr><td>onBeforeUnlock</td><td><pre>&lt;Item id='OLD'&gt;
  &lt;property&gt;value&lt;/property&gt;
&lt;/Item&gt;</pre></td><td>Context = old version</td></tr>
  <tr><td>onAfterUnlock</td><td><pre>&lt;Item id='OLD'&gt;
  &lt;property&gt;value&lt;/property&gt;
&lt;/Item&gt;</pre></td><td>Context = old version</td></tr>
<tr><td>onBeforeUnlock</td><td><pre>&lt;Item id='NEW' action="unlock"&gt;
  &lt;!-- no property data --&gt;
&lt;/Item&gt;</pre></td><td>Context = new version</td></tr>
  <tr><td>onAfterUnlock</td><td><pre>&lt;Item id='NEW' action="unlock"&gt;
  &lt;!-- no property data --&gt;
&lt;/Item&gt;</pre></td><td>Context = new version</td></tr>
</tbody>
</table>