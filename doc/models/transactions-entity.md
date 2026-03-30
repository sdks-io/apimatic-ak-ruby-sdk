
# Transactions Entity

Optionally paginated array of transactions

*This model accepts additional fields of type Object.*

## Structure

`TransactionsEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `links` | [`Links`](../../doc/models/links.md) | Optional | - |
| `transactions` | Array[[DepositTransactionDetails](../../doc/models/deposit-transaction-details.md) \| [LoanTransactionDetails](../../doc/models/loan-transaction-details.md) \| [LocTransactionDetails](../../doc/models/loc-transaction-details.md) \| [InvestmentTransactionDetails](../../doc/models/investment-transaction-details.md) \| [InsuranceTransactionDetails](../../doc/models/insurance-transaction-details.md)] \| nil | Optional | This is Array of a container for any-of cases. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "links": {
    "next": {
      "href": "href4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "prev": {
      "href": "href8",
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
  "transactions": [
    {
      "depositTransaction": {
        "accountId": "accountId0",
        "amount": 1.72,
        "category": "category8",
        "debitCreditMemo": "DEBIT",
        "description": "description0",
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

