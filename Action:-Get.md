# AML Query

```xml
<!-- SOAP_ACTION = GetItem, ApplyAML, or ApplyItem -->
<Item type='{ItemType}' action='get'>
  <!-- Criteria -->
</Item>
```
[All AML Attributes](/erdomke/Innovator.Client/wiki/Item-Attributes#used-with-actionget)

# Examples

Get multiple items by ID

```xml
<Item type="Identity" action="get" select="id"
  idlist="F13AF7BC3D7A4084AF67AB7BF938C999,A73B655731924CD0B027E4F4D5FCC999,2618D6F5A90949BAA7E920D1B04C7999"/>
```

## Item Analysis

In server method code, you can combine AML and SQL with a query such as

```xml
<Item type="{ItemType}" action="get">
  <id condition="in">(select id from innovator.[ItemType] ...)</id>
</Item>
```

As of 11sp9, this cannot be done from client queries unless the SQL is white-listed with a file under `{InstallPath}Innovator\Server\App_Data\ItemAnalysis.Suppressions.File.xml`.  Alternatively, you could disable item analysis completely in your `InnovatorServerConfig.xml` with the parameter `<operating_parameter key="parse_item" value="false" />`

# Pipeline
<table>
<thead>
  <tr><th>Event</th><th>Context</th></tr>
</thead>
<tbody>
  <tr><td>onBeforeGet</td><td><pre>&lt;Item action='get'&gt;
  &lt;!-- Criteria --&gt;
&lt;/Item&gt;</pre></td></tr>
  <tr><td>onAfterGet</td><td><pre>&lt;Result&gt;
  &lt;Item id='1234'&gt;
    &lt;!-- Properties --&gt;
  &lt;/Item&gt;
  &lt;Item id='4567'&gt;
    &lt;!-- Properties --&gt;
  &lt;/Item&gt;
&lt;/Result&gt;</pre></td></tr>
</tbody>
</table>