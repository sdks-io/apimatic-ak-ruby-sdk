
# Investment Account Annuity Balance

*This model accepts additional fields of type Object.*

## Structure

`InvestmentAccountAnnuityBalance`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `annuity_account` | [`AnnuityBalances`](../../doc/models/annuity-balances.md) | Optional | Data elements included with balances specific to annuity accounts |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "annuityAccount": {
    "accountId": "accountId6",
    "accountType": "accountType4",
    "accountNumberDisplay": "accountNumberDisplay0",
    "currency": {
      "currencyCode": "currencyCode0",
      "currencyRate": 27.48,
      "originalCurrencyCode": "originalCurrencyCode4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "description": "description6",
    "error": {
      "code": 24,
      "message": "message4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

