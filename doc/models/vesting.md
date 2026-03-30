
# Vesting

*This model accepts additional fields of type Object.*

## Structure

`Vesting`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vested_quantity` | `Float` | Optional | Vested quantity (Vested shares total qty of vesting tranche) |
| `vested_value` | `Float` | Optional | Vested balance at grant (aggregate of all vestings) |
| `vesting_date` | `DateTime` | Optional | - |
| `vest_expire_date` | `DateTime` | Optional | - |
| `vested_status` | `String` | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "vestedQuantity": 86.14,
  "vestedValue": 183.4,
  "vestingDate": "2016-03-13T12:52:32.123Z",
  "vestExpireDate": "2016-03-13T12:52:32.123Z",
  "vestedStatus": "vestedStatus6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

