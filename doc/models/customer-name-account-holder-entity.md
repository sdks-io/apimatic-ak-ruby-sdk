
# Customer Name Account Holder Entity

The end-user's name

*This model accepts additional fields of type Object.*

## Structure

`CustomerNameAccountHolderEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `first` | `String` | Optional | First or given name. This data element may contain first & last name if not separated. |
| `middle` | `String` | Optional | - |
| `last` | `String` | Optional | - |
| `prefix` | `String` | Optional | Name prefix, e.g. Mr. |
| `suffix` | `String` | Optional | Generational or academic suffix |
| `company` | `String` | Optional | Company name |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "first": "first0",
  "middle": "middle0",
  "last": "last6",
  "prefix": "prefix2",
  "suffix": "suffix6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

