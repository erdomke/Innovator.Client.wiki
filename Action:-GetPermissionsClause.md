# AML Query

```xml
<!-- SOAP_ACTION = ApplyItem or ApplyAML -->
<Item type='Method' action='GetPermissionsClause'>
  <tablename>Part</tablename>
  <!-- Optional --
  <allow_nulls>1</allow_nulls> -->
</Item>
```

# Example (Result)

```xml
<Item type="_Condition">
  <sql>([PART].id IN (SELECT id FROM [secured].[PART]('can_get', '{IDs}', '{IP Address}', '{GUID}', '{GUID}', N'{XML}')))</sql>
</Item>
```