
# Refresh Tokens

Once the ID Token expires, you will need to call the token endpoint to obtain a new set of tokens. The refresh token expiration is set by the data provider.

*This model accepts additional fields of type Object.*

## Structure

`RefreshTokens`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `grant_type` | `String` | Required | Set to `refresh_token` to indicate a new id token will be returned<br><br>**Default**: `'refresh_token'` |
| `refresh_token` | `String` | Required | The refresh token |
| `client_id` | `String` | Required | Your app's client ID from Akoya |
| `client_secret` | `String` | Required | Your app's Client secret |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "grant_type": "refresh_token",
  "refresh_token": "refresh_token6",
  "client_id": "client_id8",
  "client_secret": "client_secret4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

