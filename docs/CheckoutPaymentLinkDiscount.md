# CheckoutPaymentLinkDiscount


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**payment_method** | **str** | Meio de pagamento com desconto. | [optional] 
**type** | **str** | Tipo do desconto. | [optional] 
**value** | **int** | Valor do desconto, em centavos ou em percentual, conforme o tipo. | [optional] 
**public_description** | **str** | Texto do desconto para o cliente. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_payment_link_discount import CheckoutPaymentLinkDiscount

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutPaymentLinkDiscount from a JSON string
checkout_payment_link_discount_instance = CheckoutPaymentLinkDiscount.from_json(json)
# print the JSON string representation of the object
print(CheckoutPaymentLinkDiscount.to_json())

# convert the object into a dict
checkout_payment_link_discount_dict = checkout_payment_link_discount_instance.to_dict()
# create an instance of CheckoutPaymentLinkDiscount from a dict
checkout_payment_link_discount_from_dict = CheckoutPaymentLinkDiscount.from_dict(checkout_payment_link_discount_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


