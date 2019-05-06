# AML Query

```xml
<!-- SOAP_ACTION = GetIdentityList -->
<Item/>
```

# Example (Result):

```xml
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
  <SOAP-ENV:Body>
    <Result>{Comma-delimited list of IDs}</Result>
  </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```

# AML Query (Alternate)

```xml
<!-- SOAP_ACTION = ApplyItem or ApplyAML -->
<Item type='Method' action='GetCurrentUserIdentities'>
</Item>
```

# Example (Result):

```xml
<Result>
  <Item type="Identity" id="..." />
</Result>
```