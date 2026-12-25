# CheckoutInvoiceAmounts

Valores da fatura, em centavos.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**subtotal** | **int** | Valor antes do desconto. | [optional] 
**discount** | **int** | Desconto aplicado. | [optional] 
**total** | **int** | Valor a pagar, já com o desconto. | [optional] 
**paid** | **int** | Valor pago. | [optional] 
**refunded** | **int** | Tudo o que foi estornado. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_invoice_amounts import CheckoutInvoiceAmounts

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutInvoiceAmounts from a JSON string
checkout_invoice_amounts_instance = CheckoutInvoiceAmounts.from_json(json)
# print the JSON string representation of the object
print(CheckoutInvoiceAmounts.to_json())

# convert the object into a dict
checkout_invoice_amounts_dict = checkout_invoice_amounts_instance.to_dict()
# create an instance of CheckoutInvoiceAmounts from a dict
checkout_invoice_amounts_from_dict = CheckoutInvoiceAmounts.from_dict(checkout_invoice_amounts_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


