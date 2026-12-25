# CheckoutInvoicePaymentCard


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**brand** | **str** | Bandeira do cartão. | [optional] 
**last_digits** | **str** | Últimos quatro dígitos do cartão. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_invoice_payment_card import CheckoutInvoicePaymentCard

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutInvoicePaymentCard from a JSON string
checkout_invoice_payment_card_instance = CheckoutInvoicePaymentCard.from_json(json)
# print the JSON string representation of the object
print(CheckoutInvoicePaymentCard.to_json())

# convert the object into a dict
checkout_invoice_payment_card_dict = checkout_invoice_payment_card_instance.to_dict()
# create an instance of CheckoutInvoicePaymentCard from a dict
checkout_invoice_payment_card_from_dict = CheckoutInvoicePaymentCard.from_dict(checkout_invoice_payment_card_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


