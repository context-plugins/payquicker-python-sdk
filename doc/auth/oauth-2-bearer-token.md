
# OAuth 2 Bearer token



Documentation for accessing and setting credentials for clientside.

## Auth Credentials

| Name | Type | Description | Getter |
|  --- | --- | --- | --- |
| AccessToken | `str` | The OAuth 2.0 Access Token to use for API requests. | `access_token` |



**Note:** Auth credentials can be set using `ClientsideCredentials` object, passed in as named parameter `clientside_credentials` in the client initialization.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```python
from pqapiv2.http.auth.clientside import ClientsideCredentials
from pqapiv2.pqapiv_2_client import Pqapiv2Client

client = Pqapiv2Client(
    clientside_credentials=ClientsideCredentials(
        access_token='AccessToken'
    )
)
```


