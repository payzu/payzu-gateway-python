# InvoicePage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[InvoiceDetail]**](InvoiceDetail.md) |  | 
**next_cursor** | **str** |  | 

## Example

```python
from payzu_gateway.models.invoice_page import InvoicePage

# TODO update the JSON string below
json = "{}"
# create an instance of InvoicePage from a JSON string
invoice_page_instance = InvoicePage.from_json(json)
# print the JSON string representation of the object
print(InvoicePage.to_json())

# convert the object into a dict
invoice_page_dict = invoice_page_instance.to_dict()
# create an instance of InvoicePage from a dict
invoice_page_from_dict = InvoicePage.from_dict(invoice_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


