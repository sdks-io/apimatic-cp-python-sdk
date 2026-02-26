
# OAuth 2 Bearer token



Documentation for accessing and setting credentials for merchantIssuedJWT.

## Auth Credentials

| Name | Type | Description | Getter |
|  --- | --- | --- | --- |
| AccessToken | `str` | The OAuth 2.0 Access Token to use for API requests. | `access_token` |



**Note:** Auth credentials can be set using `MerchantIssuedJwtCredentials` object, passed in as named parameter `merchant_issued_jwt_credentials` in the client initialization.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```python
from cellpointapi.cellpointapi_client import CellpointapiClient
from cellpointapi.http.auth.merchant_issued_jwt import MerchantIssuedJwtCredentials

client = CellpointapiClient(
    merchant_issued_jwt_credentials=MerchantIssuedJwtCredentials(
        access_token='AccessToken'
    )
)
```


