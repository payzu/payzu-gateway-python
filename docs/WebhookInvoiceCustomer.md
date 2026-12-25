# WebhookInvoiceCustomer


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | ID do cliente. | 
**name** | **str** | Nome do cliente. | 
**email** | **str** | E-mail do cliente. | 
**document** | **str** | CPF ou CNPJ do cliente. | 
**document_type** | **str** | Tipo do documento. | 

## Example

```python
from payzu_gateway.models.webhook_invoice_customer import WebhookInvoiceCustomer

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookInvoiceCustomer from a JSON string
webhook_invoice_customer_instance = WebhookInvoiceCustomer.from_json(json)
# print the JSON string representation of the object
print(WebhookInvoiceCustomer.to_json())

# convert the object into a dict
webhook_invoice_customer_dict = webhook_invoice_customer_instance.to_dict()
# create an instance of WebhookInvoiceCustomer from a dict
webhook_invoice_customer_from_dict = WebhookInvoiceCustomer.from_dict(webhook_invoice_customer_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


