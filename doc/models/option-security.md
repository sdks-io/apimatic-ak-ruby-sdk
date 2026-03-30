
# Option Security

*This model accepts additional fields of type Object.*

## Structure

`OptionSecurity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `expire_date` | `DateTime` | Optional | - |
| `option_type` | `String` | Optional | - |
| `secured` | `String` | Optional | - |
| `strike_price` | `Float` | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "expireDate": "2016-03-13T12:52:32.123Z",
  "optionType": "optionType6",
  "secured": "secured2",
  "strikePrice": 147.3,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

