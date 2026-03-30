
# Investments

*This model accepts additional fields of type Object.*

## Structure

`Investments`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accounts` | Array[[InvestmentDetails](../../doc/models/investment-details.md) \| [InvestmentAccountDepositBalance](../../doc/models/investment-account-deposit-balance.md) \| [InvestmentAccountLoanBalance](../../doc/models/investment-account-loan-balance.md) \| [InvestmentAccountLocBalance](../../doc/models/investment-account-loc-balance.md) \| [InvestmentAccountInsuranceBalance](../../doc/models/investment-account-insurance-balance.md) \| [InvestmentAccountAnnuityBalance](../../doc/models/investment-account-annuity-balance.md)] \| nil | Optional | This is Array of a container for any-of cases. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "accounts": [
    {
      "investmentAccount": {
        "accountId": "accountId2",
        "accountType": "accountType2",
        "accountNumberDisplay": "accountNumberDisplay8",
        "currency": {
          "currencyCode": "currencyCode0",
          "currencyRate": 27.48,
          "originalCurrencyCode": "originalCurrencyCode4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "description": "description2",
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
    },
    {
      "investmentAccount": {
        "accountId": "accountId2",
        "accountType": "accountType2",
        "accountNumberDisplay": "accountNumberDisplay8",
        "currency": {
          "currencyCode": "currencyCode0",
          "currencyRate": 27.48,
          "originalCurrencyCode": "originalCurrencyCode4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "description": "description2",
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

