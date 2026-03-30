
# Fi Attribute Entity

Data provider-specific attribute

*This model accepts additional fields of type Object.*

## Structure

`FiAttributeEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Optional | Name of attribute |
| `value` | `String` | Optional | Value of attribute |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "openDate",
  "value": "2011-07-20",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

