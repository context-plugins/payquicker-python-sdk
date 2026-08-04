
# Prepaid Card Pending Activation Webhook

Card status changed to pending activation. See [Prepaid Cards — Webhook Events](page:webhook-events/webhookevents-prepaid-cards) for details.

## Signature Verification

This event uses the `HMAC Signature Verifier` for request verification. The event includes an `X-Signature` header that will be validated using your shared `secret-key` to ensure request authenticity.

## Headers

This event's request contains the following headers.

| Name |
|  --- |
| Content-Type |

## Payload Type

This event's request payload is of type [PrepaidCardPendingActivationWebhookRequest](../../../../doc/models/prepaid-card-pending-activation-webhook-request.md).

## Payload Example

```json
{
  "eventType": "BANKACCOUNTS.CREATED",
  "payload": {
    "token": "dest-8a3e8d5c-f799-4b41-9f05-11bbd4b552bb",
    "programUserId": "PQAPI-be274f843384f544c5ae0463a7fd87bc",
    "cardNetwork": "MASTERCARD",
    "cardNumber": "554717******7287",
    "cardPackage": "db157bea-2930-4096-9a5b-e7f662734d64",
    "country": "US",
    "createdAt": "2026-05-02T23:06:26.0000000Z",
    "currency": "USD",
    "cvv": "***",
    "expires": "05/2029",
    "status": "PENDING_ACTIVATION",
    "bankInDetails": [
      {
        "key": "BANK_ACH_ABA",
        "value": "021000021",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "key": "BANK_ACH_ACCOUNT_NUMBER",
        "value": "1234567890",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
    "capabilities": [
      "BANK_IN",
      "SET_PIN",
      "APPLEPAY",
      "GOOGLEPAY",
      "SAMSUNGPAY"
    ],
    "userToken": "user-e3874103-10bd-44cf-ab5b-1b311d57cb94",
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
from pqapiv2.models.prepaid_card_pending_activation_webhook_request import (
    PrepaidCardPendingActivationWebhookRequest,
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

    # Step 4: Pattern match for PrepaidCardPendingActivationWebhook only.
    if (
        isinstance(event, PrepaidCardPendingActivationWebhookRequest) and
        getattr(event, "event_type", None) == "PREPAIDCARDS.UPDATED.STATUS.PENDINGACTIVATION"
    ):
        print("PrepaidCardPendingActivationWebhook received")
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

