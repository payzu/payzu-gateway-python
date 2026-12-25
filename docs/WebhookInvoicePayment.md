# WebhookInvoicePayment


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | ID da tentativa. | 
**status** | **str** | Status da tentativa. | 
**method** | **str** | Meio de pagamento. | 
**amount** | **int** | Valor da tentativa, em centavos. | 
**created_at** | **datetime** | Data e hora da tentativa. | 
**paid_at** | **datetime** | Data e hora do pagamento. | 
**failed_at** | **datetime** | Data e hora da recusa. | 
**failure** | [**WebhookInvoicePaymentFailure**](WebhookInvoicePaymentFailure.md) | Motivo da recusa; nulo fora de failed. | 
**credit_card** | [**WebhookInvoicePaymentCreditCard**](WebhookInvoicePaymentCreditCard.md) | Dados do cartão; nulo no Pix. | [optional] 
**pix** | [**WebhookInvoicePaymentPix**](WebhookInvoicePaymentPix.md) | Dados do Pix; nulo no cartão. | [optional] 

## Example

```python
from payzu_gateway.models.webhook_invoice_payment import WebhookInvoicePayment

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookInvoicePayment from a JSON string
webhook_invoice_payment_instance = WebhookInvoicePayment.from_json(json)
# print the JSON string representation of the object
print(WebhookInvoicePayment.to_json())

# convert the object into a dict
webhook_invoice_payment_dict = webhook_invoice_payment_instance.to_dict()
# create an instance of WebhookInvoicePayment from a dict
webhook_invoice_payment_from_dict = WebhookInvoicePayment.from_dict(webhook_invoice_payment_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


