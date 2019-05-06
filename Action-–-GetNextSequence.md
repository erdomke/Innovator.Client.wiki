Gets the next value of a sequence

# AML Query

```xml
<!-- SOAP_ACTION = GetNextSequence -->
<Item><name>{Sequence name}</name></Item>
```

# Example (Result)

```xml
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
  <SOAP-ENV:Body>
    <ApplyItemResponse>
      <Result>ECO-000123</Result>
    </ApplyItemResponse>
  </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```