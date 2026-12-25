# WebhookInvoiceItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Nome do item. | 
**sku** | **str** | Seu código do item. | 
**quantity** | **int** | Quantidade. | 
**unit_price** | **int** | Preço unitário, em centavos. | 

## Example

```python
from payzu_gateway.models.webhook_invoice_item import WebhookInvoiceItem

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookInvoiceItem from a JSON string
webhook_invoice_item_instance = WebhookInvoiceItem.from_json(json)
# print the JSON string representation of the object
print(WebhookInvoiceItem.to_json())

# convert the object into a dict
webhook_invoice_item_dict = webhook_invoice_item_instance.to_dict()
# create an instance of WebhookInvoiceItem from a dict
webhook_invoice_item_from_dict = WebhookInvoiceItem.from_dict(webhook_invoice_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


