
# User Registration in Progress Webhook

User registration is in progress. See [Users — Webhook Events](page:webhook-events/webhookevents-users) for details.

## Signature Verification

This event uses the `HMAC Signature Verifier` for request verification. The event includes an `X-Signature` header that will be validated using your shared `secret-key` to ensure request authenticity.

## Headers

This event's request contains the following headers.

| Name |
|  --- |
| Content-Type |

## Payload Type

This event's request payload is of type [UserRegistrationInProgressWebhookRequest](../../../../doc/models/user-registration-in-progress-webhook-request.md).

## Payload Example

```json
{
  "eventType": "BANKACCOUNTS.CREATED",
  "payload": {
    "token": "user-19543ac9-83f9-4ef2-9964-71063789d0e1",
    "createdAt": "2026-05-02T22:59:08.0000000Z",
    "status": "ACTIVE",
    "programToken": "prog-8a907a6a-6aef-d6cb-14a4-301bdfeea9a5",
    "programUserId": "PQAPI-be274f843384f544c5ae0463a7fd87bc",
    "email": "edd_glover44@payquicker.testinator.com",
    "firstName": "Edd",
    "lastName": "Glover",
    "dateOfBirth": "2000-05-03",
    "userType": "INDIVIDUAL",
    "language": "en-US",
    "addresses": [
      {
        "addressType": "RESIDENTIAL",
        "addressLine1": "2083 Crona Walks",
        "addressLine2": "Suite 443",
        "addressLine3": "Deangelomouth VA  51456",
        "city": "Deangelomouth",
        "region": "VA",
        "postalCode": "51456",
        "country": "US"
      },
      {
        "addressType": "MAILING",
        "addressLine1": "9307 Kris Haven",
        "addressLine2": "Suite 010",
        "city": "New Darrion",
        "region": "SC",
        "postalCode": "65707",
        "country": "US"
      }
    ],
    "phoneNumbers": [
      {
        "number": "+15852282715",
        "country": "US",
        "numberType": "PRIMARY"
      },
      {
        "number": "+15852282715",
        "country": "US",
        "numberType": "MOBILE"
      }
    ],
    "gender": "NOT_SPECIFIED",
    "countryOfBirth": "US",
    "countryOfNationality": "US",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "timestamp": "2026-02-07T22:23:10Z",
  "meta": {
    "meta": {
      "timezone": "UTC",
      "language": "en-US",
      "requestRef": "20260207T231757Z-r1d65bb46d495mgjhC1BL1qvx400000004rg00000000c2uh",
      "version": "2026.02.01"
    },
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

## SDK Usage Example

```python
from flask import (
    Flask,
    Response,
    request,
)

from pqapiv2.events.signature_verification_failure import (
    SignatureVerificationFailure,
)
from pqapiv2.events.unknown_event import UnknownEvent
from pqapiv2.events.webhooks.webhook_events_handler import (
    WebhookEventsHandler,
)
from pqapiv2.models.user_registration_in_progress_webhook_request import (
    UserRegistrationInProgressWebhookRequest,
)
from pqapiv2.utilities.request_adapter import (
    to_core_request,
)

app = Flask(__name__)

@app.route("/webhooks", methods=[
    "POST",
])
def Webhooks() -> Response:
    # Step 1: Create the handler with your shared secret key.
    handler = WebhookEventsHandler(secret_key="your-shared-secret")

    # Step 2: Convert the incoming request using to_core_request (Django/Flask)
    #         or await to_core_request_async (FastAPI).
    core_req = to_core_request(request)

    # Step 3: Verify and parse the request into a typed event.
    event = handler.verify_and_parse_event(core_req)

    # Step 4: Pattern match for UserRegistrationInProgressWebhook only.
    if (
        isinstance(event, UserRegistrationInProgressWebhookRequest) and
        getattr(event, "event_type", None) == "USERS.UPDATED.STATUS.REGISTRATIONINPROGRESS"
    ):
        print("UserRegistrationInProgressWebhook received")
        # TODO: add handling logic
    elif isinstance(event, SignatureVerificationFailure):
        print("Signature verification failed")
        # TODO: add signature verification failure handling
    elif isinstance(event, UnknownEvent):
        print("Unknown event")
        # TODO: add unknown event handling

    # Step 5: Return 200 OK to acknowledge receipt (adjust with other codes if needed).
    return Response(status=200)
```

## Accepted Server Responses

The server should responds with one of the following status codes:

| Status Code |
|  --- |
| 200 |

