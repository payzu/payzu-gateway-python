# CheckoutInvoiceMerchant

Quem recebe o pagamento.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**display_name** | **str** | Nome de exibição da conta. Pode ser nulo. | [optional] 
**logo_url** | **str** | URL do logo da conta. Pode ser nula. | [optional] 
**brand_color** | **str** | Cor da marca. Pode ser nula. | [optional] 
**site_url** | **str** | Site da conta. Pode ser nulo. | [optional] 
**support** | [**CheckoutInvoiceMerchantSupport**](CheckoutInvoiceMerchantSupport.md) | Contatos de suporte da conta. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_invoice_merchant import CheckoutInvoiceMerchant

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutInvoiceMerchant from a JSON string
checkout_invoice_merchant_instance = CheckoutInvoiceMerchant.from_json(json)
# print the JSON string representation of the object
print(CheckoutInvoiceMerchant.to_json())

# convert the object into a dict
checkout_invoice_merchant_dict = checkout_invoice_merchant_instance.to_dict()
# create an instance of CheckoutInvoiceMerchant from a dict
checkout_invoice_merchant_from_dict = CheckoutInvoiceMerchant.from_dict(checkout_invoice_merchant_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


