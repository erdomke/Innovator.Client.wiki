To get the InBasket items

```xml
<!-- SOAP_ACTION = GetAssignedTasks -->
<params>
  <inBasketViewMode>{Enumeration: Active|Both|Pending}</inBasketViewMode>
  <workflowTasks>{Boolean: 0 or 1}</workflowTasks>
  <projectTasks>{Boolean: 0 or 1}</projectTasks>
  <actionTasks>{Boolean: 0 or 1}</actionTasks>
  <userID>{[Optional] GUID ID for the user whose InBasket is to be retrieved. }</userID>
</params>
```
 
# Example (Input):

```xml
<params>
  <inBasketViewMode>Active</inBasketViewMode>
  <workflowTasks>1</workflowTasks>
  <projectTasks>1</projectTasks>
  <actionTasks>1</actionTasks>
</params>
```

# Example (Result): 

```xml
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
  <SOAP-ENV:Body>
    <Result>
      <Item>&lt;table draw_grid="true" delim="|" enablehtml="false"&gt;&lt;thead&gt;&lt;th&gt;&lt;/th&gt;&lt;th&gt;&lt;![CDATA[Type]]&gt; ... &lt;/table&gt;</Item>
    </Result>
  </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```