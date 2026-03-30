
# Pension Source Entity

Information about a pension source.

*This model accepts additional fields of type Object.*

## Structure

`PensionSourceEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `display_name` | `String` | Optional | Name of the Source |
| `amount` | `Float` | Optional | Benefit Amount |
| `payment_option` | `String` | Optional | Form of payment |
| `as_of_date` | `DateTime` | Optional | Date benefit was calculated |
| `frequency` | [`Frequency`](../../doc/models/frequency.md) | Optional | - |
| `start_date` | `DateTime` | Optional | Assumed retirement date ‐ As of date amount is payable |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "displayName": "displayName8",
  "amount": 9.06,
  "paymentOption": "paymentOption0",
  "asOfDate": "2016-03-13T12:52:32.123Z",
  "frequency": "ANNUALLY",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

