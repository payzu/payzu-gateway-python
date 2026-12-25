# CreateInvoiceRequestItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **str** |  | [optional] 
**name** | **str** |  | [optional] 
**sku** | **str** |  | [optional] 
**amount** | **int** |  | [optional] 
**unit_price** | **int** |  | [optional] 
**quantity** | **int** |  | [optional] 

## Example

```python
from payzu_gateway.models.create_invoice_request_item import CreateInvoiceRequestItem

# TODO update the JSON string below
json = "{}"
# create an instance of CreateInvoiceRequestItem from a JSON string
create_invoice_request_item_instance = CreateInvoiceRequestItem.from_json(json)
# print the JSON string representation of the object
print(CreateInvoiceRequestItem.to_json())

# convert the object into a dict
create_invoice_request_item_dict = create_invoice_request_item_instance.to_dict()
# create an instance of CreateInvoiceRequestItem from a dict
create_invoice_request_item_from_dict = CreateInvoiceRequestItem.from_dict(create_invoice_request_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


