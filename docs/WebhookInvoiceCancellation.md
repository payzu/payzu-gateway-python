# WebhookInvoiceCancellation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reason** | **str** | Motivo do cancelamento. | 
**note** | **str** | Observação do cancelamento. | 

## Example

```python
from payzu_gateway.models.webhook_invoice_cancellation import WebhookInvoiceCancellation

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookInvoiceCancellation from a JSON string
webhook_invoice_cancellation_instance = WebhookInvoiceCancellation.from_json(json)
# print the JSON string representation of the object
print(WebhookInvoiceCancellation.to_json())

# convert the object into a dict
webhook_invoice_cancellation_dict = webhook_invoice_cancellation_instance.to_dict()
# create an instance of WebhookInvoiceCancellation from a dict
webhook_invoice_cancellation_from_dict = WebhookInvoiceCancellation.from_dict(webhook_invoice_cancellation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


