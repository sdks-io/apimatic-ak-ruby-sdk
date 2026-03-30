
# Telephone

*This model accepts additional fields of type Object.*

## Structure

`Telephone`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `number` | `String` | Optional | - |
| `type` | [`Type`](../../doc/models/type.md) | Optional | - |
| `country` | `String` | Optional | Country calling codes defined by ITU-T recommendations E.123 and E.164 |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "number": "number2",
  "type": "CELL",
  "country": "country8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

