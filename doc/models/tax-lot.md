
# Tax Lot

*This model accepts additional fields of type Object.*

## Structure

`TaxLot`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cost_basis` | `Float` | Optional | - |
| `current_value` | `Float` | Optional | - |
| `original_purchase_date` | `DateTime` | Optional | - |
| `purchased_price` | `Float` | Optional | - |
| `quantity` | `Float` | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "costBasis": 225.68,
  "currentValue": 37.64,
  "originalPurchaseDate": "2016-03-13T12:52:32.123Z",
  "purchasedPrice": 14.46,
  "quantity": 48.54,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

