
# Tax Lot an Investment Holding

*This model accepts additional fields of type Object.*

## Structure

`TaxLotAnInvestmentHolding`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cost_basis` | `Float` | Optional | Total amount of money spent acquiring this lot including any fees or commission expenses incurred. |
| `current_value` | `Float` | Optional | Lot market value |
| `original_purchase_date` | `DateTime` | Optional | Lot acquired date. |
| `postion_type` | [`PostionType`](../../doc/models/postion-type.md) | Optional | LONG, SHORT. |
| `purchased_price` | `Float` | Optional | Original purchase price. |
| `quantity` | `Float` | Optional | Lot quantity. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "costBasis": 30.72,
  "currentValue": 98.68,
  "originalPurchaseDate": "2016-03-13T12:52:32.123Z",
  "postionType": "LONG",
  "purchasedPrice": 75.5,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

