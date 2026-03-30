
# Equity Grant

*This model accepts additional fields of type Object.*

## Structure

`EquityGrant`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `grant_id` | `String` | Optional | Unique identifier of grant |
| `grant_date` | `DateTime` | Optional | Date grant was given |
| `grant_type` | `String` | Optional | Type of grant |
| `seq_num` | `Float` | Optional | - |
| `grant_price` | `Float` | Optional | Grant price |
| `grant_currency_code` | `String` | Optional | Indicates the currency of grant USD vs AUD vs EUR etc (for share awards, you will still get a USD) |
| `quantity_granted` | `Float` | Optional | Number of options |
| `quantity_outstanding` | `Float` | Optional | - |
| `expiration_date` | `DateTime` | Optional | Date grant expires |
| `vestings` | [`Array[Vesting]`](../../doc/models/vesting.md) | Optional | An array of equityGrant vestings. Provides the past, present, and future vesting schedule and percentages. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "grantId": "grantId0",
  "grantDate": "2016-03-13T12:52:32.123Z",
  "grantType": "grantType0",
  "seqNum": 174.64,
  "grantPrice": 12.16,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

