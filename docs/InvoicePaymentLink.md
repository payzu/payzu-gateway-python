# InvoicePaymentLink


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**name** | **str** |  | 
**discount** | [**PaymentLinkDiscount**](PaymentLinkDiscount.md) |  | 

## Example

```python
from payzu_gateway.models.invoice_payment_link import InvoicePaymentLink

# TODO update the JSON string below
json = "{}"
# create an instance of InvoicePaymentLink from a JSON string
invoice_payment_link_instance = InvoicePaymentLink.from_json(json)
# print the JSON string representation of the object
print(InvoicePaymentLink.to_json())

# convert the object into a dict
invoice_payment_link_dict = invoice_payment_link_instance.to_dict()
# create an instance of InvoicePaymentLink from a dict
invoice_payment_link_from_dict = InvoicePaymentLink.from_dict(invoice_payment_link_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


