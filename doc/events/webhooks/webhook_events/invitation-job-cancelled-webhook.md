
# Invitation Job Cancelled Webhook

A batch invitation job has been cancelled. See [Batch Invitations — Webhook Events](page:webhook-events/webhookevents-batch-invitations) for details.

## Signature Verification

This event uses the `HMAC Signature Verifier` for request verification. The event includes an `X-Signature` header that will be validated using your shared `secret-key` to ensure request authenticity.

## Headers

This event's request contains the following headers.

| Name |
|  --- |
| Content-Type |

## Payload Type

This event's request payload is of type [InvitationJobCancelledWebhookRequest](../../../../doc/models/invitation-job-cancelled-webhook-request.md).

## Payload Example

```json
{
  "eventType": "BANKACCOUNTS.CREATED",
  "payload": {
    "token": "jobs-ee3aed27-8b7a-48da-ab1d-e86b382d846c",
    "portalId": "ARCL1B6I34CMVKLC0",
    "filename": "API_7fc1a31f-74fe-424d-845f-b60392dfc79c.txt",
    "createdAt": "2026-02-07T22:23:09Z",
    "totalCount": 1,
    "validCount": 1,
    "invalidCount": 0,
    "type": "INVITATIONS",
    "status": "COMPLETED",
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
from pqapiv2.models.invitation_job_cancelled_webhook_request import (
    InvitationJobCancelledWebhookRequest,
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

    # Step 4: Pattern match for InvitationJobCancelledWebhook only.
    if (
        isinstance(event, InvitationJobCancelledWebhookRequest) and
        getattr(event, "event_type", None) == "INVITATIONJOBS.CANCELLED"
    ):
        print("InvitationJobCancelledWebhook received")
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

