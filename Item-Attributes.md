Every AML statement must contain one of each of the following
- `type` OR `typeId`
- `id` OR `idlist` OR `where` (unless `action="get"` and the body of the query is the criteria)
- `action`

|Attribute|Type|Usage|
|--|--|--|
|`type`|String|The ItemType name for which the Item is an instance.|
|`typeId`|String|The ItemType id for which the Item is an instance.|
|`id`|String|The unique ID value for the Item instance.|
|`idlist`|String|Comma-delimited list of unique IDs representing the items to act on.|
|`where`|String|Used instead of the id attribute to specify the `WHERE` clause for the search criteria. Include the table name with the column name using the dot notation: `where="[user].first_name like 'Tom%'"`|
|`action`|String|The name of the Method (or [Built in Action Method](/erdomke/Innovator.Client/wiki/AML-Actions)) to apply to the Item.|
|`doGetItem`|Boolean|If `0` then do not perform a final get action on the Item after the server performed that action as defined by the action attribute. Default is `1`.|

# Used with action="get"

|Attribute|Type|Usage|
|--|--|--|
|`select`|String|A comma delimited list of property names (column names) to return which is the `SELECT` clause in the SQL statement. Nested properties can be included as well, e.g. `item_number,created_by_id(first_name,last_name)`  In addition, you can choose to not return null values with syntax such as `owned_by_id[is_not_null()],managed_by_id[is_not_null()],` `team_id,id`.  Extended properties can be retrieved with `xp-*` or by name.  In addition, you can request extra data such as `xp-*(@explicit,@defined_as,@permission_id,$value)`.|
|`orderBy`|String|A comma delimited list of property names (column names) to order the results and is the `ORDER BY` clause in the SQL statement, e.g. `sort_order, created_on DESC`.|
|`page`|Integer|The page number for the results set.|
|`pagesize`|Integer|The page size for the results set.|
|`maxRecords`|Integer|This defines the absolute maximum Items to be searched in the database.|
|`levels`|Integer|The Item configuration depth to be returned. This should be used with caution because of the performance hit due to its lack of granularity in the data fetched. Use the nested Relationships style of defining your queries to do the same thing but with far greater performance.|
|`serverEvents`|Boolean|If `0` then disable the server events improving performance. Default is `1`.|
|`isCriteria`|Boolean|If `0` then include the nested structure for the Item configuration in the response but don't use it as search criteria. Default is `1`, which uses the nested structure in the request as search criteria.|
|`related_expand`|Boolean|If `0` then do not expand the `related_id` Property for the relationship Items to include the related Item. Otherwise, only return its ID.|
|`language`|String|A comma-delimited list of language codes, or `*` to return all languages. Multilingual property values is returned (if present) for all specified languages.|
|`queryType`|String|Defines which version of a versionable item to return based on the `queryDate`.  Valid values include `Effective`, `Latest`, `Released`.  See [Action: Get](/erdomke/Innovator.Client/wiki/Action:-Get#versions) for more information.|
|`queryDate`|DateTime|Date to use when the `queryType` attribute is `Latest` or `Released`.|
|`relas_only`|Boolean|If `1`, only return the contents of the `<Relationships>` tag and not the parent item.  Default is `0`.|
|`stdProps`|Boolean|Whether to include standard system properties.  Default is `1`.  If `0`, properties such as `config_id`, `created_by_id`, `current_state`, `modified_by_id`, and `permission_id` are not returned.|
|`expand`|Boolean||
|`config_path`|String||
|`returnMode`|String|Valid values are `itemsOnly` or `countOnly`.  With `itemsOnly`, page count data (e.g. `pagemax` and `itemmax` will not be returned).  With `countOnly`, item data will not be returned, but page count data will be returned.  With any other value, item data will be returned and page count data will be returned if the `page*` attributes are used.|

# Used with action="add"

|Attribute|Type|Usage|
|--|--|--|
|`do_skipOnAfterAdd`|Boolean|If `1` then don't run `onAfterAdd` server events. Default is `0`|
|`serverEvents`|Boolean|If `0` then disable server events when running the `doGetItem` only.  `onBefore/AfterAdd` events are not disabled. Default is `1`. |

# Used with action="update" | "edit"

|Attribute|Type|Usage|
|--|--|--|
|`version`|Boolean|If `0` then don't version an Item on update. Default is `1`, which is version the Item (if it's a versionable Item) on update.|
|`serverEvents`|Boolean|If `0` then disable the server events improving performance. Default is `1`. Only `Update` events are disabled, `Lock` events can be executed if using `Edit`.|
|`unlock`|Boolean|If `1`, then unlock the item after the update.|

# Used with action="copy"

|Attribute|Type|Usage|
|--|--|--|
|`do_add`|Boolean|Whether or not to add the item to the database|
|`do_lock`|Boolean|Whether or not to keep the item locked when the operation is complete|

# Used with action="copyAsNew"

|Attribute|Type|Usage|
|--|--|--|
|`lock_related`|Boolean||
|`do_lock`|Boolean|Whether or not to keep the item locked when the operation is complete|
|`useInputProperties`|Boolean||