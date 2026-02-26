
# OAuth 2 Client Credentials Grant



Documentation for accessing and setting credentials for cpdIssuedJWT.

## Auth Credentials

| Name | Type | Description | Getter |
|  --- | --- | --- | --- |
| OAuthClientId | `str` | OAuth 2 Client ID | `oauth_client_id` |
| OAuthClientSecret | `str` | OAuth 2 Client Secret | `oauth_client_secret` |
| OAuthToken | `OauthToken` | Object for storing information about the OAuth token | `oauth_token` |
| OAuthScopes | `List[OauthScopeCpdIssuedJwt]` | List of scopes that apply to the OAuth token | `oauth_scopes` |
| OAuthTokenProvider | `Callable[[OAuthToken, OAuth2], OAuthToken]` | Registers a callback for oAuth Token Provider used for automatic token fetching/refreshing. | `oauth_token_provider` |
| OAuthOnTokenUpdate | `Callable[[OAuthToken], None]` | Registers a callback for token update event. | `oauth_on_token_update` |
| OAuthClockSkew | `int` | Clock skew time in seconds applied while checking the OAuth Token expiry. | `oauth_clock_skew` |



**Note:** Auth credentials can be set using `CpdIssuedJwtCredentials` object, passed in as named parameter `cpd_issued_jwt_credentials` in the client initialization.

## Usage Example

### Client Initialization

You must initialize the client with *OAuth 2.0 Client Credentials Grant* credentials as shown in the following code snippet. This will fetch the OAuth token automatically when any of the endpoints, requiring *OAuth 2.0 Client Credentials Grant* authentication, are called.

```python
from cellpointapi.cellpointapi_client import CellpointapiClient
from cellpointapi.http.auth.cpd_issued_jwt import CpdIssuedJwtCredentials
from cellpointapi.models.oauth_scope_cpd_issued_jwt import OauthScopeCpdIssuedJwt

client = CellpointapiClient(
    cpd_issued_jwt_credentials=CpdIssuedJwtCredentials(
        oauth_client_id='OAuthClientId',
        oauth_client_secret='OAuthClientSecret',
        oauth_scopes=[
            OauthScopeCpdIssuedJwt.BUYER,
            OauthScopeCpdIssuedJwt.DASHBOARDSVIEW
        ]
    )
)
```



Your application can also manually provide an OAuthToken using the setter `oauth_token` in `CpdIssuedJwtCredentials` object. This function takes in an instance of OAuthToken containing information for authorizing client requests and refreshing the token itself.

You must have initialized the client with scopes for which you need permission to access.

### Scopes

Scopes enable your application to only request access to the resources it needs while enabling users to control the amount of access they grant to your application. Available scopes are defined in the [`OauthScopeCpdIssuedJwt`](../../doc/models/oauth-scope-cpd-issued-jwt.md) enumeration.

| Scope Name | Description |
|  --- | --- |
| `BUYER` | Pay for a created order |
| `DASHBOARDSVIEW` | View dashboards in MSS |
| `DOCUMENT_PROXY` | Transmit card data to third parties |
| `NOTESWRITE` | Able to create notes on orders and transactions |
| `NOTESREAD` | Able to read notes on orders and transactions |
| `ORDERSDOWNLOAD` | Download order data |
| `ORDERSREAD` | Read order details |
| `ORDERSWRITE` | Create,modify, or cancel an order |
| `ORDERSRETRY_FRAUD` | Able to retry a transaction in the fraud review queue |
| `PAYMENTSBULK` | Able to do bulk action on payment transaction |
| `PAYMENTSCANCEL` | Able to do cancel action on a payment transaction |
| `PAYMENTSCAPTURE` | Able to do capture action on a payment transaction |
| `PAYMENTSCAPTURE_EDIT` | Able to edit capture amount in MSS |
| `PAYMENTSDOWNLOAD` | Able to download payment transaction data |
| `PAYMENTSWRITE` | Create a payment transaction for automatic processing |
| `PAYMENTSCLOSE` | Able to close a payment transaction |
| `PAYMENTSCAPTURE_RECONCILE` | Able to view and perform reconcile action on capture transactions in the reconciliation queue |
| `QUEUESEXTERNAL_CANCEL_FAILURE` | Able to view external cancel failure transactions |
| `QUEUESEXTERNAL_CAPTURE_FAILURE` | Able to view external capture failure transactions |
| `QUEUESEXTERNAL_REFUND_FAILURE` | Able to view external refund failure transactions |
| `QUEUESHIGH_VALUE_AUTHORIZED` | Able to view high value authorization transaction |
| `QUEUESINTERNAL_CANCEL_FAILURE` | Able to view internal cancel failure transactions |
| `QUEUESINTERNAL_CAPTURE_FAILURE` | Able to view internal capture failure transactions |
| `QUEUESINTERNAL_REFUND_FAILURE` | Able to view internal refund failure transactions |
| `QUEUESRECONCILIATION_FAILURE` | Able to view reconciliation message failure transaction |
| `REFUNDSBULK` | Able to perform bulk actions on refund transaction |
| `REFUNDSDOWNLOAD` | Able to download refund data |
| `REFUNDSREFUND` | Able to do manual refund action on a refund transaction |
| `REFUNDSWRITE` | Able to create and edit refunds |
| `REFUNDSCLOSE` | Able to close a refund transaction |
| `REFUNDSREFUND_RECONCILE` | Able to view and perform reconcile action on refund transactions in the reconciliation queue |
| `REVIEW_POOLPOSTAUTH_FRAUD_RETRY` | Able to view transactions in the post-auth fraud retry review pool |

### Adding OAuth Token Update Callback

Whenever the OAuth Token gets updated, the provided callback implementation will be executed. For instance, you may use it to store your access token whenever it gets updated.

```python
from cellpointapi.cellpointapi_client import CellpointapiClient
from cellpointapi.http.auth.cpd_issued_jwt import CpdIssuedJwtCredentials
from cellpointapi.models.oauth_scope_cpd_issued_jwt import OauthScopeCpdIssuedJwt

client = CellpointapiClient(
    cpd_issued_jwt_credentials=CpdIssuedJwtCredentials(
        oauth_client_id='OAuthClientId',
        oauth_client_secret='OAuthClientSecret',
        oauth_scopes=[
            OauthScopeCpdIssuedJwt.BUYER,
            OauthScopeCpdIssuedJwt.DASHBOARDSVIEW
        ],
        oauth_on_token_update=(lambda oauth_token:
                                # Add the callback handler to perform operations like save to DB or file etc.
                                # It will be triggered whenever the token gets updated
                                save_token_to_database(oauth_token))
    )
)
```

### Adding Custom OAuth Token Provider

To authorize a client using a stored access token, set up the `oauth_token_provider` in `CpdIssuedJwtCredentials` along with the other auth parameters before creating the client:

```python
from cellpointapi.cellpointapi_client import CellpointapiClient
from cellpointapi.http.auth.cpd_issued_jwt import CpdIssuedJwtCredentials
from cellpointapi.models.oauth_scope_cpd_issued_jwt import OauthScopeCpdIssuedJwt

def _oauth_token_provider(last_oauth_token, auth_manager):
    # Add the callback handler to provide a new OAuth token
    # It will be triggered whenever the last provided o_auth_token is null or expired
    oauth_token = load_token_from_database()
    if oauth_token is None:
        oauth_token = auth_manager.fetch_token()
    return oauth_token


client = CellpointapiClient(
    cpd_issued_jwt_credentials=CpdIssuedJwtCredentials(
        oauth_client_id='OAuthClientId',
        oauth_client_secret='OAuthClientSecret',
        oauth_scopes=[
            OauthScopeCpdIssuedJwt.BUYER,
            OauthScopeCpdIssuedJwt.DASHBOARDSVIEW
        ],
        oauth_token_provider=_oauth_token_provider
    )
)
```


