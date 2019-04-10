# Example (search)

```xml
<Item type="ItemType" action="ES_Search">
  <query_text>query</query_text>
  <start>0</start>
  <rows>10</rows>
  <Relationships>
    <Item type="Facet">
      <solr_name>ai_d_b_is_current</solr_name>
      <name>is_current</name>
      <Relationships>
        <Item type="FacetValue"><value>true</value><is_selected>1</is_selected></Item>
      </Relationships>
    </Item>
  </Relationships>
</Item>
```

# Example (result)

```xml
<AML>
  <Item type="Result">
    <result_count>12</result_count>
    <offset_start>0</offset_start>
    <Relationships>
      <Item type="ResultItem" is_found="1">
        <Relationships>
          <Item type="Property">
            <name>id</name>
            <value>AAF9ADB56C8C45F39098C8EA297DDF73</value>
            <value_type>text</value_type>
            <is_ui>0</is_ui>
            <label>Item ID</label>
          </Item>
          <Item type="Property">
            <name>aes_can_disc</name>
            <value />
            <Relationships>
              <Item type="Property">
                <name />
                <value>2</value>
                <value_type>int</value_type>
              </Item>
            </Relationships>
            <value_type>array</value_type>
          </Item>
        </Relationships>
        <itemtype_color>rgb(163, 163, 163);</itemtype_color>
        <itemtype_icon>../images/File.svg</itemtype_icon>
      </Item>
      <Item type="Facet">
        <name>aes_doc_type</name>
        <value />
        <solr_name>aes_doc_type</solr_name>
        <Relationships>
          <Item type="Property">
            <name>File</name>
            <value>11</value>
            <value_type>int</value_type>
          </Item>
        </Relationships>
        <label>ItemType</label>
      </Item>
      <Item type="Highlight">
        <id>AAF9ADB56C8C45F39098C8EA297DDF73</id>
        <Relationships>
          <Item type="Property">
            <name>content</name>
            <value />
            <Relationships>
              <Item type="Property">
                <name />
                <value>Some sample text [es_start_selection]query[es_end_selection] with more text after</value>
                <value_type>text</value_type>
              </Item>
            </Relationships>
            <value_type>array</value_type>
          </Item>
        </Relationships>
      </Item>
    </Relationships>
  </Item>
</AML>
```