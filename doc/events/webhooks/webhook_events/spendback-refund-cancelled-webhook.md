
# Spendback Refund Cancelled Webhook

A spendback refund quote has been cancelled. See [Spendback Refunds — Webhook Events](page:webhook-events/webhookevents-spendback-refunds) for details.

## Signature Verification

This event uses the `HMAC Signature Verifier` for request verification. The event includes an `X-Signature` header that will be validated using your shared `secret-key` to ensure request authenticity.

## Headers

This event's request contains the following headers.

| Name |
|  --- |
| Content-Type |

## Payload Type

This event's request payload is of type [SpendbackRefundCancelledWebhookRequest](../../../../doc/models/spendback-refund-cancelled-webhook-request.md).

## Payload Example

```json
{
  "eventType": "BANKACCOUNTS.CREATED",
  "payload": {
    "token": "rfnd-8975eb51-1baf-4549-a1d3-93f4f03d9c96",
    "portalId": "FOCL1BEC8SCDNJ32B",
    "amount": "2.00",
    "formattedAmount": "$2.00 USD",
    "acceptanceMode": "MANUAL_ACCEPT",
    "clientRefundRef": "f2dfcbc1369d44268888b6590756a79a",
    "createdAt": "2026-05-02T23:05:48.0000000Z",
    "currency": "USD",
    "memo": "Customer return — restocking",
    "note": "Funds returned to payee wallet",
    "sourceToken": "acct-89469bb7-daa0-4a30-8739-65e3490b3272",
    "destinationToken": "user-9051a6a6-1c86-4666-8f93-79251ce7039d",
    "spendbackPortalId": "FOCL1BEC8SCDNJ32A",
    "spendbackToken": "spnd-ae020490-edc1-4f96-b584-f989685a08bc",
    "clientSpendbackRef": "ac7d1dd70ac04100b59546f31863b139",
    "programUserId": "PQAPI-72e774e1dc536d06b3499797eccae2aa",
    "email": "dyn1bec8scdnj2wo__alberta.purdy@payquicker.testinator.com",
    "quoteStatus": "PENDING_ACCEPTANCE",
    "receiptStatus": "COMPLETE",
    "receiptToken": "rcpt-c3c60011-1b62-4267-97e8-596bd1dcaa5f",
    "transferType": "REFUND",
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
from pqapiv2.models.spendback_refund_cancelled_webhook_request import (
    SpendbackRefundCancelledWebhookRequest,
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

    # Step 4: Pattern match for SpendbackRefundCancelledWebhook only.
    if (
        isinstance(event, SpendbackRefundCancelledWebhookRequest) and
        getattr(event, "event_type", None) == "SPENDBACKREFUNDQUOTES.CANCELLED"
    ):
        print("SpendbackRefundCancelledWebhook received")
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

