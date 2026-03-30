
# Open Order Entity

Information on an open order.

*This model accepts additional fields of type Object.*

## Structure

`OpenOrderEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order_id` | `String` | Optional | Long term persistent identity of the order. Id for this order transaction. |
| `security_id` | `String` | Optional | Unique identifier of the security. |
| `security_id_type` | [`SecurityIdType`](../../doc/models/security-id-type.md) | Optional | Security identifier type |
| `symbol` | `String` | Optional | Market symbol |
| `description` | `String` | Optional | Description of order |
| `units` | `Float` | Optional | Number of units (shares, bonds, etc.) |
| `order_type` | [`OrderType`](../../doc/models/order-type.md) | Optional | Type of order. |
| `order_date` | `DateTime` | Optional | Order date |
| `unit_price` | `Float` | Optional | Unit price |
| `unit_type` | [`UnitTypeOpenOrderEntity`](../../doc/models/unit-type-open-order-entity.md) | Optional | Type of unit. |
| `order_duration` | [`OrderDuration`](../../doc/models/order-duration.md) | Optional | This order is good for DAY, GOODTILLCANCEL, IMMEDIATE |
| `sub_account` | [`SubAccount`](../../doc/models/sub-account.md) | Optional | - |
| `limit_price` | `Float` | Optional | Limit Price |
| `stop_price` | `Float` | Optional | Stop price |
| `inv_401_k_source` | [`Inv401KSourceOpenOrderEntity`](../../doc/models/inv-401-k-source-open-order-entity.md) | Optional | For 401(k) accounts, source of money for this order. Default if not present is OTHERNONVEST. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "orderId": "orderId4",
  "securityId": "securityId6",
  "securityIdType": "VALOR",
  "symbol": "symbol0",
  "description": "description2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

