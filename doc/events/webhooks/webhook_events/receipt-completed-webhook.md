
# Receipt Completed Webhook

Receipt status changed to completed. See [Receipts — Webhook Events](page:webhook-events/webhookevents-receipts) for details.

## Signature Verification

This event uses the `HMAC Signature Verifier` for request verification. The event includes an `X-Signature` header that will be validated using your shared `secret-key` to ensure request authenticity.

## Headers

This event's request contains the following headers.

| Name |
|  --- |
| Content-Type |

## Payload Type

This event's request payload is of type [ReceiptCompletedWebhookRequest](../../../../doc/models/receipt-completed-webhook-request.md).

## Payload Example

```json
{
  "eventType": "BANKACCOUNTS.CREATED",
  "payload": {
    "token": "rcpt-c3c60011-1b62-4267-97e8-596bd1dcaa5f",
    "type": "PAYMENT_RETRACTION",
    "createdAt": "2026-05-02T23:04:37.0000000Z",
    "sign": "DEBIT",
    "sourceToken": "user-9051a6a6-1c86-4666-8f93-79251ce7039d",
    "destinationToken": "acct-89469bb7-daa0-4a30-8739-65e3490b3272",
    "programUserId": "PQAPI-72e774e1dc536d06b3499797eccae2aa",
    "email": "alberta.purdy@payquicker.testinator.com",
    "portalId": "FOCL1BEC8SCDNJ31J",
    "amount": "-2.00",
    "formattedAmount": "($2.00) USD",
    "currency": "USD",
    "status": "COMPLETE",
    "description": "Retraction for FOCL1BEC8SCDNJ31G",
    "deliveryDetails": {
      "expectedDelivery": "SAME_DAY",
      "expectedDeliveryTime": "0001-01-01T21:00:00Z",
      "minimumDeliveryMinutes": 4,
      "maximumDeliveryMinutes": 152,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "details": {
      "bankAccountId": "021000021",
      "bankAccountIdType": "BANK_ACH_ABA",
      "bankName": "JPMorgan Chase Bank",
      "bankId": "021000021",
      "bankIdType": "BANK_ACH_ABA",
      "beneficaryName": "Alberta Purdy",
      "memo": "Retraction for original payment",
      "note": "Retraction Initiated By Company",
      "correlationToken": "pmnt-7d631de0-3467-4ece-b408-29dc748ed615",
      "processorReference": "c3c600111b62426797e8596bd1dcaa5f",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "fxRate": {
      "destinationAmount": "-2.00",
      "destinationCurrency": "USD",
      "destinationFormattedAmount": "($2.00) USD",
      "rate": "1.00",
      "sourceAmount": "-2.00",
      "sourceCurrency": "USD",
      "sourceFormattedAmount": "($2.00) USD"
    },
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
from pqapiv2.models.receipt_completed_webhook_request import (
    ReceiptCompletedWebhookRequest,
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

    # Step 4: Pattern match for ReceiptCompletedWebhook only.
    if (
        isinstance(event, ReceiptCompletedWebhookRequest) and
        getattr(event, "event_type", None) == "RECEIPTS.UPDATED.STATUS.COMPLETED"
    ):
        print("ReceiptCompletedWebhook received")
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

