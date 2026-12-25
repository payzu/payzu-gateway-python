# WebhookInvoice


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | ID da fatura. | 
**external_reference** | **str** | Número do pedido ou outra referência no seu sistema. | 
**subscription_id** | **str** | ID da assinatura da fatura; nulo fora de assinatura. | [optional] 
**status** | **str** |  | [optional] 
**url** | **str** | Página da fatura, para o cliente pagar; paga, ela é o comprovante. | [optional] 
**description** | **str** | Descrição da fatura. | [optional] 
**created_at** | **datetime** | Data e hora da criação. | [optional] 
**updated_at** | **datetime** | Data e hora da última alteração. | [optional] 
**amounts** | [**InvoiceAmounts**](InvoiceAmounts.md) |  | [optional] 
**billing** | [**WebhookInvoiceBilling**](WebhookInvoiceBilling.md) |  | [optional] 
**items** | [**List[WebhookInvoiceItem]**](WebhookInvoiceItem.md) | Itens da fatura. | [optional] 
**payment_settings** | [**WebhookInvoicePaymentSettings**](WebhookInvoicePaymentSettings.md) |  | [optional] 
**checkout** | [**InvoiceCheckout**](InvoiceCheckout.md) |  | [optional] 
**customer** | [**WebhookInvoiceCustomer**](WebhookInvoiceCustomer.md) | Cliente; nulo na fatura sem cliente, até a primeira tentativa de pagamento na página. | [optional] 
**subscription** | [**InvoiceSubscription**](InvoiceSubscription.md) | Assinatura da fatura; nula fora de assinatura. | [optional] 
**payment_link** | [**WebhookInvoicePaymentLink**](WebhookInvoicePaymentLink.md) | Link de pagamento da compra; nulo fora de link. | [optional] 
**payments** | [**List[WebhookInvoicePayment]**](WebhookInvoicePayment.md) | Tentativas de pagamento, da mais nova para a mais antiga. | [optional] 
**refunds** | [**List[WebhookInvoiceRefund]**](WebhookInvoiceRefund.md) | Estornos, do mais novo para o mais antigo. | [optional] 
**cancellation** | [**WebhookInvoiceCancellation**](WebhookInvoiceCancellation.md) | Cancelamento; nulo se a fatura não está cancelada. | [optional] 
**chargeback** | [**WebhookInvoiceChargeback**](WebhookInvoiceChargeback.md) | Contestação; nula sem contestação. | [optional] 
**metadata** | **object** | Dados adicionais da sua integração. Sem dados, o valor é null. | [optional] 

## Example

```python
from payzu_gateway.models.webhook_invoice import WebhookInvoice

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookInvoice from a JSON string
webhook_invoice_instance = WebhookInvoice.from_json(json)
# print the JSON string representation of the object
print(WebhookInvoice.to_json())

# convert the object into a dict
webhook_invoice_dict = webhook_invoice_instance.to_dict()
# create an instance of WebhookInvoice from a dict
webhook_invoice_from_dict = WebhookInvoice.from_dict(webhook_invoice_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


