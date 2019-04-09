# AML Query

```xml
<!-- SOAP_ACTION = ApplyItem or ApplyAML -->
<Item type="Method" action="ODataRequestConvert">
  <action>toAML</action>
  <method>POST</method>
  <url>http://vault/odata/method.CalculateCost</url>
  <service_root>http://vault/odata</service_root>
  <request_body><![CDATA[{
  "@odata.type": "#Document",
  "id": "FBCC74FC",
  "item_number": "DOC-01",
  "Document File": [
    {
      "id": "40F16369",
      "related_id": {
        "id": "2778F0A17FDF4095A497A9A27B594376",
        "filename": "6d039e86857376a761b87c4d559953e2.jpg"
      }
    }
  ]
}]]></request_body>
</Item>
```

# Example (Result)

```xml
<Item type="Document" action="CalculateCost">
  <id>FBCC74FC</id>
  <item_number>DOC-01</item_number>
  <Document_x0020_File>
    <id>40F16369</id>
    <related_id>
      <id>2778F0A17FDF4095A497A9A27B594376</id>
      <filename>6d039e86857376a761b87c4d559953e2.jpg</filename>
    </related_id>
  </Document_x0020_File>
</Item>
```