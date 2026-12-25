# WebhookInvoicePaymentPixPayer


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Nome de quem pagou. | 
**document** | **str** | CPF ou CNPJ de quem pagou. | 

## Example

```python
from payzu_gateway.models.webhook_invoice_payment_pix_payer import WebhookInvoicePaymentPixPayer

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookInvoicePaymentPixPayer from a JSON string
webhook_invoice_payment_pix_payer_instance = WebhookInvoicePaymentPixPayer.from_json(json)
# print the JSON string representation of the object
print(WebhookInvoicePaymentPixPayer.to_json())

# convert the object into a dict
webhook_invoice_payment_pix_payer_dict = webhook_invoice_payment_pix_payer_instance.to_dict()
# create an instance of WebhookInvoicePaymentPixPayer from a dict
webhook_invoice_payment_pix_payer_from_dict = WebhookInvoicePaymentPixPayer.from_dict(webhook_invoice_payment_pix_payer_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


