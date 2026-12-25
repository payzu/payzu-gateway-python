# InvoiceCustomer


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**name** | **str** |  | 
**email** | **str** |  | 
**document** | **str** |  | 
**document_type** | **str** |  | 
**phone** | **str** |  | 

## Example

```python
from payzu_gateway.models.invoice_customer import InvoiceCustomer

# TODO update the JSON string below
json = "{}"
# create an instance of InvoiceCustomer from a JSON string
invoice_customer_instance = InvoiceCustomer.from_json(json)
# print the JSON string representation of the object
print(InvoiceCustomer.to_json())

# convert the object into a dict
invoice_customer_dict = invoice_customer_instance.to_dict()
# create an instance of InvoiceCustomer from a dict
invoice_customer_from_dict = InvoiceCustomer.from_dict(invoice_customer_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


