
# Telephone Number

Standard for international phone numbers

*This model accepts additional fields of type Object.*

## Structure

`TelephoneNumber`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`TypeTelephoneNumber`](../../doc/models/type-telephone-number.md) | Optional | Type of phone number: HOME, BUSINESS, CELL, FAX |
| `country` | `String` | Optional | Country calling codes defined by ITU-T recommendations E.123 and E.164 |
| `number` | `String` | Optional | Telephone subscriber number defined by ITU-T recommendation E.164<br><br>**Constraints**: *Pattern*: `\d+` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "CELL",
  "country": "country8",
  "number": "number8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

