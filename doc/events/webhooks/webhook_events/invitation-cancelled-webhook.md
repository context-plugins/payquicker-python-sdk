
# Invitation Cancelled Webhook

An invitation has been cancelled. See [Invitations — Webhook Events](page:webhook-events/webhookevents-invitations) for details.

## Signature Verification

This event uses the `HMAC Signature Verifier` for request verification. The event includes an `X-Signature` header that will be validated using your shared `secret-key` to ensure request authenticity.

## Headers

This event's request contains the following headers.

| Name |
|  --- |
| Content-Type |

## Payload Type

This event's request payload is of type [InvitationCancelledWebhookRequest](../../../../doc/models/invitation-cancelled-webhook-request.md).

## Payload Example

```json
{
  "eventType": "BANKACCOUNTS.CREATED",
  "payload": {
    "token": "invt-7f09b8e6-59d3-4c53-8a6f-8cdb1403b97d",
    "programToken": "prog-15945a09-4e81-e758-ef04-c774fc30efc8",
    "key": "<INVITATION_KEY>",
    "url": "https://tenant.mypayquicker.build/Welcome?invitationId=<INVITATION_KEY>",
    "status": "PENDING",
    "registrationStatus": "NOT_STARTED",
    "currency": "USD",
    "createdAt": "2026-03-25T12:03:09.0000000Z",
    "programUserId": "00f1537c-963e-4b9a-98ce-c496255002d5",
    "email": "marcel74@payquicker.testinator.com",
    "userToken": "user-18773ac9-83f9-4ef2-9964-71063789cad3",
    "notifyUser": false,
    "issueCard": false,
    "firstName": "Marcel",
    "lastName": "Glover",
    "language": "en-US",
    "userType": "INDIVIDUAL",
    "dateOfBirth": "1985-04-15",
    "addresses": [
      {
        "addressType": "RESIDENTIAL",
        "addressLine1": "2083 Crona Walks",
        "addressLine2": "Suite 443",
        "city": "Deangelomouth",
        "region": "VA",
        "postalCode": "51456",
        "country": "US"
      }
    ],
    "phoneNumbers": [
      {
        "number": "+15852282715",
        "country": "US",
        "numberType": "MOBILE"
      }
    ],
    "primaryUserToken": "user-19543ac9-83f9-4ef2-9964-71063789d0e1",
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
from pqapiv2.models.invitation_cancelled_webhook_request import (
    InvitationCancelledWebhookRequest,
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

    # Step 4: Pattern match for InvitationCancelledWebhook only.
    if (
        isinstance(event, InvitationCancelledWebhookRequest) and
        getattr(event, "event_type", None) == "INVITATIONS.CANCELLED"
    ):
        print("InvitationCancelledWebhook received")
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

