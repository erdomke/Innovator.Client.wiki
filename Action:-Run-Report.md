# AML Query

```xml
<!-- SOAP_ACTION = ApplyAML or ApplyItem -->
<Item type="Method" action="Run Report">
  <report_name>{Report Name}</report_name>
  <AML>
    {AML to Retreive Item.  Note that a typeId attribute is often required or errors can occur.}
  </AML>
</Item>
```

# Example (Input):

```xml
<Item type="Method" action="Run Report">
  <report_name>ME Dashboard</report_name>
  <AML>
    <Item type="Team" id="2291675007934035AC4125513249B999"/>
  </AML>
</Item>
```

# Example (Result):

```xml
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
  <SOAP-ENV:Body>
    <Result>&lt;!DOCTYPE html&gt;&lt;html xmlns:user="urn:user-scripts" ... </Result>
  </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```