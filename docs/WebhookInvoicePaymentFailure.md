# WebhookInvoicePaymentFailure


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**stage** | **str** | Etapa que recusou. | 
**code** | **str** | Código da recusa. | 
**message** | **str** | Orientação que você pode mostrar ao comprador. | 

## Example

```python
from payzu_gateway.models.webhook_invoice_payment_failure import WebhookInvoicePaymentFailure

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookInvoicePaymentFailure from a JSON string
webhook_invoice_payment_failure_instance = WebhookInvoicePaymentFailure.from_json(json)
# print the JSON string representation of the object
print(WebhookInvoicePaymentFailure.to_json())

# convert the object into a dict
webhook_invoice_payment_failure_dict = webhook_invoice_payment_failure_instance.to_dict()
# create an instance of WebhookInvoicePaymentFailure from a dict
webhook_invoice_payment_failure_from_dict = WebhookInvoicePaymentFailure.from_dict(webhook_invoice_payment_failure_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


