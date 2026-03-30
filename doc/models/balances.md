
# Balances

*This model accepts additional fields of type Object.*

## Structure

`Balances`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accounts` | Array[[DepositBalanceDetails](../../doc/models/deposit-balance-details.md) \| [LoanBalanceDetails](../../doc/models/loan-balance-details.md) \| [LocBalanceDetails](../../doc/models/loc-balance-details.md) \| [InvestmentBalanceDetails](../../doc/models/investment-balance-details.md) \| [InsuranceBalanceDetails](../../doc/models/insurance-balance-details.md) \| [AnnuityBalanceDetails](../../doc/models/annuity-balance-details.md)] \| nil | Optional | This is Array of a container for any-of cases. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "accounts": [
    {
      "depositAccount": {
        "accountId": "accountId0",
        "accountType": "accountType0",
        "accountNumberDisplay": "accountNumberDisplay6",
        "currency": {
          "currencyCode": "currencyCode0",
          "currencyRate": 27.48,
          "originalCurrencyCode": "originalCurrencyCode4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "description": "description0",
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

