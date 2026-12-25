# WebhookInvoicePaymentPix

Dados do Pix; nulo no cartão.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**qr_code_text** | **str** | Pix copia e cola. | 
**expires_at** | **datetime** | Quando o QR Code vence. | 
**end_to_end_id** | **str** | ID do Pix no Banco Central; nulo até o pagamento. | 
**payer** | [**WebhookInvoicePaymentPixPayer**](WebhookInvoicePaymentPixPayer.md) | Quem pagou o Pix, quando informado; nulo quando não. | 

## Example

```python
from payzu_gateway.models.webhook_invoice_payment_pix import WebhookInvoicePaymentPix

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookInvoicePaymentPix from a JSON string
webhook_invoice_payment_pix_instance = WebhookInvoicePaymentPix.from_json(json)
# print the JSON string representation of the object
print(WebhookInvoicePaymentPix.to_json())

# convert the object into a dict
webhook_invoice_payment_pix_dict = webhook_invoice_payment_pix_instance.to_dict()
# create an instance of WebhookInvoicePaymentPix from a dict
webhook_invoice_payment_pix_from_dict = WebhookInvoicePaymentPix.from_dict(webhook_invoice_payment_pix_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


