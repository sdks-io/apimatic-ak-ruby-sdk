
# Debt Security

*This model accepts additional fields of type Object.*

## Structure

`DebtSecurity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `call_date` | `DateTime` | Optional | - |
| `call_price` | `Float` | Optional | - |
| `coupon_mature_frequency` | `String` | Optional | - |
| `coupon_rate` | `Float` | Optional | - |
| `par_value` | `Float` | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "callDate": "2016-03-13T12:52:32.123Z",
  "callPrice": 70.3,
  "couponMatureFrequency": "couponMatureFrequency4",
  "couponRate": 39.78,
  "parValue": 207.38,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

