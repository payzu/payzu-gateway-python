# WebhookInvoiceRefund


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | ID do estorno. | 
**status** | **str** | Status do estorno. | 
**amount** | **int** | Valor estornado, em centavos. | 
**requested_at** | **datetime** | Data e hora do pedido. | 
**confirmed_at** | **datetime** | Data e hora da confirmação. | 
**failed_at** | **datetime** | Data e hora da recusa. | 
**failure** | [**WebhookInvoiceRefundFailure**](WebhookInvoiceRefundFailure.md) | Vem nulo: o motivo da recusa do estorno não é registrado. | 

## Example

```python
from payzu_gateway.models.webhook_invoice_refund import WebhookInvoiceRefund

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookInvoiceRefund from a JSON string
webhook_invoice_refund_instance = WebhookInvoiceRefund.from_json(json)
# print the JSON string representation of the object
print(WebhookInvoiceRefund.to_json())

# convert the object into a dict
webhook_invoice_refund_dict = webhook_invoice_refund_instance.to_dict()
# create an instance of WebhookInvoiceRefund from a dict
webhook_invoice_refund_from_dict = WebhookInvoiceRefund.from_dict(webhook_invoice_refund_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


