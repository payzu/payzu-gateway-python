# InvoiceRefund


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**origin** | **str** |  | 
**status** | **str** |  | 
**amount** | **int** |  | 
**currency** | **str** |  | 
**requested_at** | **str** |  | 
**confirmed_at** | **str** |  | 

## Example

```python
from payzu_gateway.models.invoice_refund import InvoiceRefund

# TODO update the JSON string below
json = "{}"
# create an instance of InvoiceRefund from a JSON string
invoice_refund_instance = InvoiceRefund.from_json(json)
# print the JSON string representation of the object
print(InvoiceRefund.to_json())

# convert the object into a dict
invoice_refund_dict = invoice_refund_instance.to_dict()
# create an instance of InvoiceRefund from a dict
invoice_refund_from_dict = InvoiceRefund.from_dict(invoice_refund_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


