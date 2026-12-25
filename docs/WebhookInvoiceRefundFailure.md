# WebhookInvoiceRefundFailure


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | Código da recusa. | 
**message** | **str** | Motivo da recusa. | 

## Example

```python
from payzu_gateway.models.webhook_invoice_refund_failure import WebhookInvoiceRefundFailure

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookInvoiceRefundFailure from a JSON string
webhook_invoice_refund_failure_instance = WebhookInvoiceRefundFailure.from_json(json)
# print the JSON string representation of the object
print(WebhookInvoiceRefundFailure.to_json())

# convert the object into a dict
webhook_invoice_refund_failure_dict = webhook_invoice_refund_failure_instance.to_dict()
# create an instance of WebhookInvoiceRefundFailure from a dict
webhook_invoice_refund_failure_from_dict = WebhookInvoiceRefundFailure.from_dict(webhook_invoice_refund_failure_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


