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

# Versions

With versionable items, specific rules dictate which version/generation of a matching item is returned:
- If IDs are specified (as an `id` attribute, `idlist` attribute, or `id` element), then the versions with those specific IDs are returned.
- If generation criteria is specified, then all versions matching the criteria (including the generation criteria) will be returned.  For example, to return all versions of a particular item, use a query such as `<Item><config_id>@id</config_id><generation condition="gt">0</generation></Item>`
- If the `queryType` attribute is specified, then the maximum matching version will be returned that also matches the following criteria.  (In these examples, `@queryDate` is the value of the `queryDate` attribute.)
  - `Latest`: `modified_on <= @queryDate`
  - `Released`: `release_date <= @queryDate`
  - `Effective`: `effective_date <= GetUtcDate() and is_released = 1 and (superseded_date is null or superseded_date > GetUtcDate())`
- In all other situations, the generation where `is_current = 1` is returned. Aras maintains this field such that it always maps to the record that has the maximum generation for any given `config_id`.

# Item Analysis

In server method code, you can combine AML and SQL with a query such as

```xml
<Item type="{ItemType}" action="get">
  <id condition="in">(select id from innovator.[ItemType] ...)</id>
</Item>
```

As of 11sp9, this cannot be done from client queries.  In particular:

- **Allowed**: `<Item where="[Part].keyed_name = 'Test Part'">`
- **Not Allowed**: `<Item where="[Part].created_on > DateAdd(d, -7, GetUtcDate())">`  The only functions allowed are `GetDate` and `GetUtcDate`
- **Not Allowed**: `<Item where="[Part].id in (select id from ...)">` or `<Item><id condition="in">(select id from ...)</id></Item>` Sub-selects are no longer allowed.
- **Not Allowed**: `<Item type="Method" action="CustomMethod" where="user_name = 'John'">` Properties which appear in the where clause must belong to the item type in the `type` attribute

This extra security can be bypassed if the SQL is white-listed with a file under `{InstallPath}Innovator\Server\App_Data\ItemAnalysis.Suppressions.File.xml`.  Alternatively, you could disable item analysis completely in your [[Innovator Server Config]] with the parameter `<operating_parameter key="parse_item" value="false" />`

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