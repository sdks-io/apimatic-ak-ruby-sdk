
# Obtain Tokens

The issued JWT will have an expiration that is set by the provider and will be valid only for the data permissioned by the end-user.

Required:

- `grant_type`. Use `authorization_code` as the grant type.
- `redirect_uri`. You must include your app's registered redirect uri.
- `code`. To obtain id and refresh tokens, you must first obtain an authorization code. Pass it in the body of the request as code. Note, the code expires in 5 minutes.

*This model accepts additional fields of type Object.*

## Structure

`ObtainTokens`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `grant_type` | `String` | Required | Set to `authorization_code` to indicate an authorization code will be returned<br><br>**Default**: `'authorization_code'` |
| `redirect_uri` | `String` | Required | URI where user will be redirected after end-users authorization is complete. It must be the same as the URI called in the authorization request |
| `code` | `String` | Required | Authorization code from end-user's authentication. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "grant_type": "authorization_code",
  "redirect_uri": "redirect_uri0",
  "code": "code0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

