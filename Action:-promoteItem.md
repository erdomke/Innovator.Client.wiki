# AML Query

```xml
<!-- SOAP_ACTION = PromoteItem, ApplyAML, or ApplyItem -->
<AML>
  <Item type="{Item Type}" action="promoteItem" id="{ID of Item}">
    <state>{Name of the new state}</state>
    <comments>{Additional comments to store in history.  Optional.}</comments>
  </Item>
</AML>
```

# Example (Input):

```xml
<AML>
  <Item type="Sourcing List" action="promoteItem" id="F0DA7AC31E3341B0B033F0ABF2B807EB">
    <state>Evaluating</state>
    <comments>Some comments</comments>
  </Item>
</AML>
```

# Example (Result):

```xml
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
  <SOAP-ENV:Body>
    <ApplyItemResponse>
      <Result>Ok.</Result>
    </ApplyItemResponse>
    <Message>
      <event name="ids_modified" value="F0DA7AC31E3341B0B033F0ABF2B807EB|..." />
    </Message>
  </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```