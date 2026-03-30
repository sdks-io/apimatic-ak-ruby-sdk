
# Insurance Balances

Data elements included with balances specific to insurance accounts

*This model accepts additional fields of type Object.*

## Structure

`InsuranceBalances`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account_id` | `String` | Required | Long-term persistent identity of the account. Not an account number. This identity must be unique to the owning institution. |
| `account_type` | `String` | Optional | The type of an account. For instance, CHECKING, SAVINGS, 401K, etc. |
| `account_number_display` | `String` | Optional | Account display number for the end user’s handle at owning institution. This is to be displayed by the Interface Provider. |
| `currency` | [`CurrencyEntity`](../../doc/models/currency-entity.md) | Optional | Indicates the currency code used by the account. May also include currency rate. |
| `description` | `String` | Optional | - |
| `error` | [`ErrorEntityInsuranceBalances`](../../doc/models/error-entity-insurance-balances.md) | Optional | Present if an error was encountered while retrieving this account |
| `fi_attributes` | [`Array[FiAttributeEntity]`](../../doc/models/fi-attribute-entity.md) | Optional | - |
| `nickname` | `String` | Optional | Name given by the user. Used in UIs to assist in account selection |
| `product_name` | `String` | Optional | Marketed product name for this account.  Used in UIs to assist in account selection |
| `status` | [`Status`](../../doc/models/status.md) | Optional | The status of an account. |
| `line_of_business` | `String` | Optional | The line of business, such as consumer, consumer joint, small business, corporate, etc. |
| `balance_type` | [`BalanceType`](../../doc/models/balance-type.md) | Optional | ASSET (positive transaction amount increases balance), LIABILITY (positive transaction amount decreases balance) |
| `interest_rate` | `Float` | Optional | Interest Rate of Account |
| `interest_rate_type` | [`InterestRateType`](../../doc/models/interest-rate-type.md) | Optional | The type of interest rate. FIXED or VARIABLE. |
| `interest_rate_as_of` | `DateTime` | Optional | Date of account’s interest rate |
| `last_activity_date` | `DateTime` | Optional | Date that last transaction occurred on account |
| `micr_number` | `String` | Optional | MICR Number. (Magnetic Ink Character Recognition) |
| `parent_account_id` | `String` | Optional | Long-term persistent identity of the parent account. This is used to group accounts. |
| `prior_interest_rate` | `Float` | Optional | Previous Interest Rate of Account |
| `transfer_in` | `TrueClass \| FalseClass` | Optional | Account is eligible for incoming transfers |
| `transfer_out` | `TrueClass \| FalseClass` | Optional | Account is eligible for outgoing transfers |
| `account_category` | [`AccountCategory`](../../doc/models/account-category.md) | Optional | The account category of the insurance account. Possible enums: DEPOSIT_ACCOUNT, INVESTMENT_ACCOUNT, LOAN_ACCOUNT, LOC_ACCOUNT, INSURANCE_ACCOUNT |
| `policy_coverage_amount` | `Float` | Optional | Total amount of money the user is insured for. |
| `policy_end_date` | `DateTime` | Optional | The premium end date. |
| `policy_premium` | `Float` | Optional | The amount of the user's premium. |
| `policy_premium_term` | [`PolicyPremiumTerm`](../../doc/models/policy-premium-term.md) | Optional | he payment term for the premium. MONTHLY or ANNUAL. |
| `policy_start_date` | `DateTime` | Optional | The premium start date. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "accountId": "8e931a0c-ffac-40c5-88dd-528ee347feec",
  "accountType": "CHECKING",
  "accountNumberDisplay": "xxx1414",
  "description": "Bank Interest Checking",
  "nickname": "My account (nickname)",
  "productName": "Interest Checking",
  "lineOfBusiness": "CONSUMER",
  "interestRate": 0.05,
  "parentAccountId": "8e931a0c-ffac-40c5-88dd-528ee347feec",
  "priorInterestRate": 0.06,
  "currency": {
    "currencyCode": "currencyCode0",
    "currencyRate": 27.48,
    "originalCurrencyCode": "originalCurrencyCode4",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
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
}
```

