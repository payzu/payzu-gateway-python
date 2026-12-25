# InvoiceAmounts


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**subtotal** | **int** |  | 
**discount** | **int** |  | 
**total** | **int** |  | 
**paid** | **int** |  | 
**refunded** | **int** |  | 

## Example

```python
from payzu_gateway.models.invoice_amounts import InvoiceAmounts

# TODO update the JSON string below
json = "{}"
# create an instance of InvoiceAmounts from a JSON string
invoice_amounts_instance = InvoiceAmounts.from_json(json)
# print the JSON string representation of the object
print(InvoiceAmounts.to_json())

# convert the object into a dict
invoice_amounts_dict = invoice_amounts_instance.to_dict()
# create an instance of InvoiceAmounts from a dict
invoice_amounts_from_dict = InvoiceAmounts.from_dict(invoice_amounts_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


