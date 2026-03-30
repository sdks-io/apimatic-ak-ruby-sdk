
# Address

Postal address

*This model accepts additional fields of type Object.*

## Structure

`Address`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `line_1` | `String` | Optional | Address line 1. May contain full address if not separated |
| `line_2` | `String` | Optional | Address line 2 |
| `line_3` | `String` | Optional | Address line 3 |
| `city` | `String` | Optional | City |
| `state` | `String` | Optional | State or province. Deprecated, will remove in FDX V6.0 |
| `region` | `String` | Optional | State or province or territory. Replaces "state" property |
| `postal_code` | `String` | Optional | Postal code |
| `country` | `String` | Optional | ISO 3166 Country Code |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "line1": "line10",
  "line2": "line22",
  "line3": "line30",
  "city": "city8",
  "state": "state4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

