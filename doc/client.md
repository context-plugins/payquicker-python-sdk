
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| api_version | `str` | Date-based API Version specified in the header *required* on all calls.<br>*Default*: `"2026.02.01"` |
| sandbox_instance | `SandboxInstance` | *Default*: `"sandbox"` |
| uat_instance | `UatInstance` | *Default*: `"uat1"` |
| environment | [`Environment`](../README.md#environments) | The API environment. <br> **Default: `Environment.SANDBOX`** |
| http_client_instance | `Union[Session, HttpClientProvider]` | The Http Client passed from the sdk user for making requests |
| override_http_client_configuration | `bool` | The value which determines to override properties of the passed Http Client from the sdk user |
| http_call_back | `HttpCallBack` | The callback value that is invoked before and after an HTTP call is made to an endpoint |
| timeout | `float` | The value to use for connection timeout. <br> **Default: 30** |
| max_retries | `int` | The number of times to retry an endpoint call if it fails. <br> **Default: 0** |
| backoff_factor | `float` | A backoff factor to apply between attempts after the second try. <br> **Default: 2** |
| retry_statuses | `Array of int` | The http statuses on which retry is to be done. <br> **Default: [408, 413, 429, 500, 502, 503, 504, 521, 522, 524, 408, 413, 429, 500, 502, 503, 504, 521, 522, 524]** |
| retry_methods | `Array of string` | The http methods on which retry is to be done. <br> **Default: ["GET", "PUT", "GET", "PUT"]** |
| proxy_settings | [`ProxySettings`](../doc/proxy-settings.md) | Optional proxy configuration to route HTTP requests through a proxy server. |
| logging_configuration | [`LoggingConfiguration`](../doc/logging-configuration.md) | The SDK logging configuration for API calls |
| server_credentials | [`ServerCredentials`](auth/oauth-2-client-credentials-grant.md) | The credential object for OAuth 2 Client Credentials Grant |
| clientside_credentials | [`ClientsideCredentials`](auth/oauth-2-bearer-token.md) | The credential object for OAuth 2 Bearer token |

The API client can be initialized as follows:

## Code-Based Client Initialization

```python
import logging

from pqapiv2.configuration import Environment
from pqapiv2.http.auth.clientside import ClientsideCredentials
from pqapiv2.http.auth.server import ServerCredentials
from pqapiv2.logging.configuration.api_logging_configuration import LoggingConfiguration
from pqapiv2.logging.configuration.api_logging_configuration import RequestLoggingConfiguration
from pqapiv2.logging.configuration.api_logging_configuration import ResponseLoggingConfiguration
from pqapiv2.models.oauth_scope_server import OauthScopeServer
from pqapiv2.models.sandbox_instance import SandboxInstance
from pqapiv2.models.uat_instance import UatInstance
from pqapiv2.pqapiv_2_client import Pqapiv2Client

client = Pqapiv2Client(
    api_version='2026.02.01',
    server_credentials=ServerCredentials(
        oauth_client_id='OAuthClientId',
        oauth_client_secret='OAuthClientSecret',
        oauth_scopes=[
            OauthScopeServer.READONLY,
            OauthScopeServer.MODIFY
        ]
    ),
    clientside_credentials=ClientsideCredentials(
        access_token='AccessToken'
    ),
    environment=Environment.SANDBOX,
    sandbox_instance=SandboxInstance.SANDBOX,
    uat_instance=UatInstance.UAT1,
    logging_configuration=LoggingConfiguration(
        log_level=logging.INFO,
        request_logging_config=RequestLoggingConfiguration(
            log_body=True
        ),
        response_logging_config=ResponseLoggingConfiguration(
            log_headers=True
        )
    )
)
```

## Environment-Based Client Initialization

```python
from pqapiv2.pqapiv_2_client import Pqapiv2Client

# Specify the path to your .env file if it’s located outside the project’s root directory.
client = Pqapiv2Client.from_environment(dotenv_path='/path/to/.env')
```

See the [Environment-Based Client Initialization](../doc/environment-based-client-initialization.md) section for details.

## PQ API v2 Client

The gateway for the SDK. This class acts as a factory for the Apis and also holds the configuration of the SDK.

## Apis

| Name | Description |
|  --- | --- |
| accounts | Gets AccountsApi |
| agreements | Gets AgreementsApi |
| balances | Gets BalancesApi |
| compliance | Gets ComplianceApi |
| documents | Gets DocumentsApi |
| user_events | Gets UserEventsApi |
| transfers | Gets TransfersApi |
| prepaid_cards | Gets PrepaidCardsApi |
| programs | Gets ProgramsApi |
| receipts | Gets ReceiptsApi |
| statements | Gets StatementsApi |
| users | Gets UsersApi |
| webhooks_subscriptions | Gets WebhooksSubscriptionsApi |
| jobs | Gets JobsApi |
| authorizations | Gets AuthorizationsApi |
| instruments | Gets InstrumentsApi |
| invitations | Gets InvitationsApi |
| sensitive_card_operations | Gets SensitiveCardOperationsApi |
| oauth_authorization | Gets OauthAuthorizationApi |

