# InvoiceBilling


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cycle_number** | **int** |  | 
**due_at** | **str** |  | 
**expires_at** | **str** |  | 
**paid_at** | **str** |  | 
**canceled_at** | **str** |  | 
**refunded_at** | **str** |  | 
**chargedback_at** | **str** |  | 
**dispute_alerted_at** | **str** |  | 

## Example

```python
from payzu_gateway.models.invoice_billing import InvoiceBilling

# TODO update the JSON string below
json = "{}"
# create an instance of InvoiceBilling from a JSON string
invoice_billing_instance = InvoiceBilling.from_json(json)
# print the JSON string representation of the object
print(InvoiceBilling.to_json())

# convert the object into a dict
invoice_billing_dict = invoice_billing_instance.to_dict()
# create an instance of InvoiceBilling from a dict
invoice_billing_from_dict = InvoiceBilling.from_dict(invoice_billing_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


