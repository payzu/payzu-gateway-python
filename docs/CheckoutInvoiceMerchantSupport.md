# CheckoutInvoiceMerchantSupport


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**whatsapp** | **str** | WhatsApp de suporte. Pode ser nulo. | [optional] 
**email** | **str** | E-mail de suporte. Pode ser nulo. | [optional] 
**phone** | **str** | Telefone de suporte. Pode ser nulo. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_invoice_merchant_support import CheckoutInvoiceMerchantSupport

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutInvoiceMerchantSupport from a JSON string
checkout_invoice_merchant_support_instance = CheckoutInvoiceMerchantSupport.from_json(json)
# print the JSON string representation of the object
print(CheckoutInvoiceMerchantSupport.to_json())

# convert the object into a dict
checkout_invoice_merchant_support_dict = checkout_invoice_merchant_support_instance.to_dict()
# create an instance of CheckoutInvoiceMerchantSupport from a dict
checkout_invoice_merchant_support_from_dict = CheckoutInvoiceMerchantSupport.from_dict(checkout_invoice_merchant_support_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


