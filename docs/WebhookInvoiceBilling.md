# WebhookInvoiceBilling


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cycle_number** | **int** | Ciclo da assinatura, com a adesão no ciclo 0; nulo fora de assinatura. | 
**due_at** | **datetime** | Vencimento. | 
**expires_at** | **datetime** | Limite para pagar. | 
**paid_at** | **datetime** | Data e hora do pagamento. | 
**canceled_at** | **datetime** | Data e hora do cancelamento. | 
**refunded_at** | **datetime** | Data e hora do estorno. | 
**chargedback_at** | **datetime** | Data e hora da contestação. | 

## Example

```python
from payzu_gateway.models.webhook_invoice_billing import WebhookInvoiceBilling

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookInvoiceBilling from a JSON string
webhook_invoice_billing_instance = WebhookInvoiceBilling.from_json(json)
# print the JSON string representation of the object
print(WebhookInvoiceBilling.to_json())

# convert the object into a dict
webhook_invoice_billing_dict = webhook_invoice_billing_instance.to_dict()
# create an instance of WebhookInvoiceBilling from a dict
webhook_invoice_billing_from_dict = WebhookInvoiceBilling.from_dict(webhook_invoice_billing_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


