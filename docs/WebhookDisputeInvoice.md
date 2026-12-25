# WebhookDisputeInvoice


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | ID da fatura. | 
**external_reference** | **str** | Número do pedido ou outra referência no seu sistema. | 
**status** | **str** | Status da fatura. | [optional] 
**url** | **str** | Página da fatura. | [optional] 

## Example

```python
from payzu_gateway.models.webhook_dispute_invoice import WebhookDisputeInvoice

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookDisputeInvoice from a JSON string
webhook_dispute_invoice_instance = WebhookDisputeInvoice.from_json(json)
# print the JSON string representation of the object
print(WebhookDisputeInvoice.to_json())

# convert the object into a dict
webhook_dispute_invoice_dict = webhook_dispute_invoice_instance.to_dict()
# create an instance of WebhookDisputeInvoice from a dict
webhook_dispute_invoice_from_dict = WebhookDisputeInvoice.from_dict(webhook_dispute_invoice_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


