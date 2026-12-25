# WebhookInvoicePaymentLink


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | ID do link. | 
**name** | **str** | Nome do link. | 

## Example

```python
from payzu_gateway.models.webhook_invoice_payment_link import WebhookInvoicePaymentLink

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookInvoicePaymentLink from a JSON string
webhook_invoice_payment_link_instance = WebhookInvoicePaymentLink.from_json(json)
# print the JSON string representation of the object
print(WebhookInvoicePaymentLink.to_json())

# convert the object into a dict
webhook_invoice_payment_link_dict = webhook_invoice_payment_link_instance.to_dict()
# create an instance of WebhookInvoicePaymentLink from a dict
webhook_invoice_payment_link_from_dict = WebhookInvoicePaymentLink.from_dict(webhook_invoice_payment_link_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


