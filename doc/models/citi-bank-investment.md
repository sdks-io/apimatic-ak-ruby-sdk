
# Citi Bank Investment

*This model accepts additional fields of type Object.*

## Structure

`CitiBankInvestment`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account_id` | `String` | Required | Long-term persistent identity of the account. Not an account number. This identity must be unique to the owning institution. |
| `account_type` | `String` | Optional | The type of an account. For instance, CHECKING, SAVINGS, 401K, etc. |
| `account_number_display` | `String` | Optional | Account display number for the end user’s handle at owning institution. This is to be displayed by the Interface Provider. |
| `currency` | [`CurrencyEntity`](../../doc/models/currency-entity.md) | Optional | Indicates the currency code used by the account. May also include currency rate. |
| `description` | `String` | Optional | - |
| `error` | [`ErrorEntityCitiBankInvestment`](../../doc/models/error-entity-citi-bank-investment.md) | Optional | Present if an error was encountered while retrieving this account |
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
| `allowed_check_writing` | `TrueClass \| FalseClass` | Optional | Check writing privileges |
| `allowed_option_trade` | `TrueClass \| FalseClass` | Optional | Allowed to trade options |
| `broker_id` | `String` | Optional | Unique identifier FI |
| `calendar_year_for_401_k` | `String` | Optional | Date for this calendar year for 401K account |
| `employer_name` | `String` | Optional | Name of the employer in investment 401k Plan |
| `margin` | `TrueClass \| FalseClass` | Optional | Margin trading is allowed |
| `plan_id` | `String` | Optional | Plan number for Investment 401k plan |
| `available_cash_balance` | `Float` | Optional | Cash balance across all sub-accounts. Should include sweep funds. |
| `balance_as_of` | `DateTime` | Optional | As-of date of balances |
| `balance_list` | [`Array[InvestmentBalanceList]`](../../doc/models/investment-balance-list.md) | Optional | Balance List. Name value pair aggregate. |
| `current_value` | `Float` | Optional | Total current value of all investments |
| `daily_change` | `Float` | Optional | Daily change |
| `margin_balance` | `Float` | Optional | Margin balance |
| `percentage_change` | `Float` | Optional | Percentage change |
| `rollover_amount` | `Float` | Optional | Rollover amount |
| `short_balance` | `Float` | Optional | Short balance |
| `holdings` | [`CitiBankInvestmentHoldings`](../../doc/models/citi-bank-investment-holdings.md) | Optional | - |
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

