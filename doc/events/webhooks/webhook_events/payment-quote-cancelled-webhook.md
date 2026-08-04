
# Payment Quote Cancelled Webhook

A payment quote has been cancelled. See [Payments — Webhook Events](page:webhook-events/webhookevents-payments) for details.

## Signature Verification

This event uses the `HMAC Signature Verifier` for request verification. The event includes an `X-Signature` header that will be validated using your shared `secret-key` to ensure request authenticity.

## Headers

This event's request contains the following headers.

| Name |
|  --- |
| Content-Type |

## Payload Type

This event's request payload is of type [PaymentQuoteCancelledWebhookRequest](../../../../doc/models/payment-quote-cancelled-webhook-request.md).

## Payload Example

```json
{
  "eventType": "BANKACCOUNTS.CREATED",
  "payload": {
    "token": "pmnt-c338dbd3-2b39-4ac5-9af1-3a1f691128ae",
    "portalId": "FOCL1BEC8SCDNJ2ZK",
    "amount": "2.00",
    "formattedAmount": "$2.00 USD",
    "acceptanceMode": "MANUAL_ACCEPT",
    "clientPaymentRef": "e53e963f051f4aa588a7515f13c82f3a",
    "createdAt": "2026-05-02T23:03:50.0000000Z",
    "currency": "USD",
    "destinationToken": "user-a2b8de56-c273-4ec0-8ede-0f677237812b",
    "programUserId": "PQAPI-a6f83b0f903fc540ee1cb41ed137983c",
    "email": "dyn1bec8scdnj2zk__alberta7@payquicker.testinator.com",
    "purpose": "BONUS",
    "sourceToken": "acct-89469bb7-daa0-4a30-8739-65e3490b3272",
    "quoteStatus": "PENDING_ACCEPTANCE",
    "transferType": "PAYMENT",
    "memo": "Q2 performance bonus",
    "note": "Reissued after retracted payment",
    "receiptStatus": "COMPLETE",
    "receiptToken": "rcpt-c3c60011-1b62-4267-97e8-596bd1dcaa5f",
    "notBefore": "2026-05-03T00:00:00.0000000Z",
    "notAfter": "2026-06-03T00:00:00.0000000Z",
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
from pqapiv2.models.payment_quote_cancelled_webhook_request import (
    PaymentQuoteCancelledWebhookRequest,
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

    # Step 4: Pattern match for PaymentQuoteCancelledWebhook only.
    if (
        isinstance(event, PaymentQuoteCancelledWebhookRequest) and
        getattr(event, "event_type", None) == "PAYMENTQUOTES.CANCELLED"
    ):
        print("PaymentQuoteCancelledWebhook received")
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

