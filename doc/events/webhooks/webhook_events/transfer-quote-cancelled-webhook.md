
# Transfer Quote Cancelled Webhook

A transfer quote has been cancelled. See [Transfers — Webhook Events](page:webhook-events/webhookevents-transfers) for details.

## Signature Verification

This event uses the `HMAC Signature Verifier` for request verification. The event includes an `X-Signature` header that will be validated using your shared `secret-key` to ensure request authenticity.

## Headers

This event's request contains the following headers.

| Name |
|  --- |
| Content-Type |

## Payload Type

This event's request payload is of type [TransferQuoteCancelledWebhookRequest](../../../../doc/models/transfer-quote-cancelled-webhook-request.md).

## Payload Example

```json
{
  "eventType": "BANKACCOUNTS.CREATED",
  "payload": {
    "token": "xfer-b1080c38-a6d7-467b-b7d6-fbfe52141021",
    "portalId": "FOCL1BEC8SCDNJ2ZM",
    "clientTransferRef": "c23a4e8c-7f0f-47ea-b833-fc985e01051d",
    "createdAt": "2026-05-02T23:03:34.0000000Z",
    "deliveryDetails": {
      "expectedDelivery": "SAME_DAY",
      "minimumDeliveryMinutes": 4,
      "maximumDeliveryMinutes": 152,
      "expectedDeliveryTime": "2016-03-13T12:52:32.123Z",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "amount": "-0.01",
    "formattedAmount": "($0.01) USD",
    "acceptanceMode": "MANUAL_ACCEPT",
    "currency": "USD",
    "destinationToken": "user-d18a0948-292e-45cd-94f6-7bb885f62842",
    "fee": {
      "category": "COMPANY",
      "distribution": [],
      "source": "TRANSACTION",
      "totalAmount": "0.00",
      "transactionAmount": "0.00",
      "type": "BANK_TRANSFER",
      "valueAmount": "0.00",
      "valueType": "PERCENTAGE",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "fxRate": {
      "destinationAmount": "-0.01",
      "destinationCurrency": "USD",
      "destinationFormattedAmount": "($0.01) USD",
      "rate": "1.00",
      "sourceAmount": "-0.01",
      "sourceCurrency": "USD",
      "sourceFormattedAmount": "($0.01) USD",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "memo": "Q1 incentive transfer",
    "note": "Reissued after retraction",
    "sourceToken": "acct-89469bb7-daa0-4a30-8739-65e3490b3272",
    "programUserId": "PQAPI-01866a624144f0e5f05e18de0c72d8a9",
    "email": "dyn1bec8scdnj2z4__neva_block@payquicker.testinator.com",
    "quoteStatus": "ACCEPTED",
    "receiptStatus": "COMPLETE",
    "receiptToken": "rcpt-0838989a-7a5c-4e87-8466-ed1a7d31d9c0",
    "lockside": "SOURCE",
    "method": "ACCOUNT_TO_ACCOUNT_TRANSFER",
    "transferType": "TRANSFER",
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
from pqapiv2.models.transfer_quote_cancelled_webhook_request import (
    TransferQuoteCancelledWebhookRequest,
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

    # Step 4: Pattern match for TransferQuoteCancelledWebhook only.
    if (
        isinstance(event, TransferQuoteCancelledWebhookRequest) and
        getattr(event, "event_type", None) == "TRANSFERQUOTES.CANCELLED"
    ):
        print("TransferQuoteCancelledWebhook received")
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

