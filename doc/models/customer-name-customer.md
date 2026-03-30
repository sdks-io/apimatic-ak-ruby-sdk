
# Customer Name Customer

The end-user's name

*This model accepts additional fields of type Object.*

## Structure

`CustomerNameCustomer`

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
  "first": "first2",
  "middle": "middle2",
  "last": "last4",
  "prefix": "prefix4",
  "suffix": "suffix4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

