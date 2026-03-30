# Payments

Payments

```ruby
payments_controller = client.payments
```

## Class Name

`PaymentsController`


# Payment-Networks

This product supports use cases such as payment enablement or account opening. The response includes identifiers necessary to make ACH and RTP payments. Identifiers include account number, routing number, identifier type (actual or tokenized account number), and payment network type such as ACH or RTP.

<br>
To see the response schema, select the `200` response below. For an example payload response, see the `200` example response below the *Try it* feature.

> 🛑
> 
> The *id_token* should be used as the bearer token with this call.

```ruby
def payment_networks(version,
                     provider_id,
                     account_id,
                     x_akoya_interaction_type: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `String` | Template, Required | Akoya major version number. Do not use minor version numbers. For instance, use v2 and not v2.2 |
| `provider_id` | `String` | Template, Required | Id of provider |
| `account_id` | `String` | Template, Required | Account Identifier |
| `x_akoya_interaction_type` | [`XAkoyaInteractionType`](../../doc/models/x-akoya-interaction-type.md) | Header, Optional | Optional but recommended header to include with each data request.<br>Allowed values are `user` or `batch`.<br>`user` indicates a request is prompted by an end-user action.<br>`batch` indicates the request is part of a batch process. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`ArrayOfAccountPaymentNetworks`](../../doc/models/array-of-account-payment-networks.md).

## Example Usage

```ruby
version = 'v2'

provider_id = 'mikomo'

account_id = ':accountId'

x_akoya_interaction_type = XAkoyaInteractionType::BATCH

result = payments_controller.payment_networks(
  version,
  provider_id,
  account_id,
  x_akoya_interaction_type: x_akoya_interaction_type
)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Example Response *(as JSON)*

```json
{
  "paymentNetworks": [
    {
      "bankId": "125000024",
      "identifier": "454992210071",
      "identifierType": "ACCOUNT_NUMBER",
      "type": "US_ACH",
      "transferIn": true,
      "transferOut": true
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | 602 - Customer does not have authorization to perform this action. The customer may have revoked access through provider and would need to reauthenticate. | [`ErrorEntityException`](../../doc/models/error-entity-exception.md) |
| 403 | 403 - The `providerId` is wrong or your app doesn't have a subscription to the provider. | [`ErrorEntityException`](../../doc/models/error-entity-exception.md) |
| 404 | 701 - Account not found. The `accountId` may be wrong. | [`ErrorEntityException`](../../doc/models/error-entity-exception.md) |

