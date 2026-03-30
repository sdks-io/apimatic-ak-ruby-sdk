
# Delivery Address

*This model accepts additional fields of type Object.*

## Structure

`DeliveryAddress`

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
| `type` | `String` | Optional | Type of address location. One of BUSINESS, HOME, MAILING |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "line1": "line18",
  "line2": "line20",
  "line3": "line38",
  "city": "city4",
  "state": "state8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

