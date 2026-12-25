# PayZu Gateway for Python: guide for AI agents

Official Python SDK for the PayZu Gateway API: invoices by card, Pix and boleto, payment links, plans, subscriptions, customers, disputes and webhooks. It runs on a server: the key never goes to a browser or an app.

## Install

```bash
pip install payzu-gateway
```

Python 3.10 or later.

## First call

```python
import os

import payzu_gateway

configuration = payzu_gateway.Configuration(
    host="https://api.gateway.sandbox.payzu.dev",
    access_token=os.environ["PAYZU_TOKEN"],
)

with payzu_gateway.ApiClient(configuration) as client:
    invoice = payzu_gateway.InvoicesApi(client).create_merchant_invoice(
        idempotency_key="pedido-1234",
        create_invoice_request=payzu_gateway.CreateInvoiceRequest(
            description="Pedido 1234",
            items=[payzu_gateway.CreateInvoiceRequestItem(name="Camiseta", quantity=1, unit_price=9990)],
            payment_methods=["pix", "credit_card"],
            customer=payzu_gateway.CreateInvoiceRequestCustomer(
                name="Maria Silva", email="maria@example.com", document="52998224725"
            ),
        ),
    )
    print(invoice.id, invoice.url)
```

- Key: environment variable `PAYZU_TOKEN`. Never write it in the code.
- Sandbox: `https://api.gateway.sandbox.payzu.dev`
- Production: `https://api.payzu.io`

## Rules

1. **Amounts are integers in cents**: `9990` is R$ 99,90.
2. **Send one `Idempotency-Key` per request.** To repeat it, send the same key and the same body within 24 hours: nothing is done twice. Where the key does not protect, such as saving a card or defending a dispute, read the result before repeating: https://docs.payzu.com.br/docs/gateway/idempotencia.md
3. **No answer is not a failure.** After a timeout or a 5xx, read the invoice before repeating, and repeat only with the same key.
4. **Created is not paid.** Confirm by the webhook or by reading the invoice again.
5. **Card data does not go through your server.** Send the customer to the `url` of the invoice, or tokenize the card in the browser.
6. **Check the signature of every webhook** before trusting it, on the raw body: https://docs.payzu.com.br/docs/gateway/assinatura-dos-webhooks.md
7. **Webhook bodies** are read with the model `WebhookPayload`: decide by `event.type` and use `event.id` to not process the same event twice.

## Classes

`InvoicesApi`, `SubscriptionsApi`, `PlansApi`, `CustomersApi`, `CardsApi`, `DisputesApi`, `WebhooksApi`, `SettingsApi`, `CheckoutApi`, `OauthApi`, `AccountApi`, `CurrenciesApi`, `PaymentsApi`, `RefundsApi`, `LinksApi`. The folder `docs` has every operation and field.

## Errors

```python
import json

try:
    ...  # chamada
except payzu_gateway.ApiException as error:
    print(error.status, json.loads(error.body)["code"])
```

Decide by `code`, not by the message. Support: https://suporte.payzu.com.br

| Code | What to do |
|---|---|
| `PZ001` | Fix the fields in `details`. |
| `PZ109` | The charge may have passed. Read the invoice before anything else. |

## Read more

- Gateway in one file: https://docs.payzu.com.br/gateway/llms-full.txt
- Any page of the documentation as Markdown: add `.md` to its address, as in https://docs.payzu.com.br/docs/gateway/sobre.md

## Working on this code

- Everything is generated from the public OpenAPI. Do not edit it.
- This repository receives one release at a time and does not take issues or pull requests.
