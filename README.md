# PayZu Gateway para Python

SDK oficial da API PayZu Gateway: faturas, assinaturas, planos, clientes, cartões, links de pagamento, contestações e webhooks.

IA: leia o [AGENTS.md](https://github.com/payzu/payzu-gateway-python/blob/main/AGENTS.md).

## Instalação

```bash
pip install payzu-gateway
```

Python 3.10 ou superior.

## Primeira chamada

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

Valores são inteiros em centavos: `9990` é R$ 99,90.

## Ambientes

| Ambiente | Endereço |
|---|---|
| Teste | `https://api.gateway.sandbox.payzu.dev` |
| Produção | `https://api.payzu.io` |

Cada ambiente tem a sua chave.

## Erros

```python
import json

try:
    ...  # chamada
except payzu_gateway.ApiException as error:
    print(error.status, json.loads(error.body)["code"])
```

Decida pelo código, que não muda, e não pela mensagem.

## Classes

`InvoicesApi`, `SubscriptionsApi`, `PlansApi`, `CustomersApi`, `CardsApi`, `DisputesApi`, `WebhooksApi`, `SettingsApi`, `CheckoutApi`, `OauthApi`, `AccountApi`, `CurrenciesApi`, `PaymentsApi`, `RefundsApi`, `LinksApi`.

As operações e os campos de cada uma estão em [docs](https://github.com/payzu/payzu-gateway-python/tree/main/docs).

## Documentação

[docs.payzu.com.br](https://docs.payzu.com.br)

## Licença

MIT
