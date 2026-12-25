# WebhookInvoiceChargeback


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | ID da contestação. | 
**status** | **str** | Status da contestação. | 

## Example

```python
from payzu_gateway.models.webhook_invoice_chargeback import WebhookInvoiceChargeback

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookInvoiceChargeback from a JSON string
webhook_invoice_chargeback_instance = WebhookInvoiceChargeback.from_json(json)
# print the JSON string representation of the object
print(WebhookInvoiceChargeback.to_json())

# convert the object into a dict
webhook_invoice_chargeback_dict = webhook_invoice_chargeback_instance.to_dict()
# create an instance of WebhookInvoiceChargeback from a dict
webhook_invoice_chargeback_from_dict = WebhookInvoiceChargeback.from_dict(webhook_invoice_chargeback_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


