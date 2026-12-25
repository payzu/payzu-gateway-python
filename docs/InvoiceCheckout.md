# InvoiceCheckout


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**redirect_url** | **str** |  | 
**cancel_url** | **str** |  | 

## Example

```python
from payzu_gateway.models.invoice_checkout import InvoiceCheckout

# TODO update the JSON string below
json = "{}"
# create an instance of InvoiceCheckout from a JSON string
invoice_checkout_instance = InvoiceCheckout.from_json(json)
# print the JSON string representation of the object
print(InvoiceCheckout.to_json())

# convert the object into a dict
invoice_checkout_dict = invoice_checkout_instance.to_dict()
# create an instance of InvoiceCheckout from a dict
invoice_checkout_from_dict = InvoiceCheckout.from_dict(invoice_checkout_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


