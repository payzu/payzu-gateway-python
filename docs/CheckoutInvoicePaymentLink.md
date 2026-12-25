# CheckoutInvoicePaymentLink


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | ID do link. | [optional] 
**name** | **str** | Nome do link. | [optional] 
**discount** | [**CheckoutPaymentLinkDiscount**](CheckoutPaymentLinkDiscount.md) | Desconto do link; nulo sem desconto. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_invoice_payment_link import CheckoutInvoicePaymentLink

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutInvoicePaymentLink from a JSON string
checkout_invoice_payment_link_instance = CheckoutInvoicePaymentLink.from_json(json)
# print the JSON string representation of the object
print(CheckoutInvoicePaymentLink.to_json())

# convert the object into a dict
checkout_invoice_payment_link_dict = checkout_invoice_payment_link_instance.to_dict()
# create an instance of CheckoutInvoicePaymentLink from a dict
checkout_invoice_payment_link_from_dict = CheckoutInvoicePaymentLink.from_dict(checkout_invoice_payment_link_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


