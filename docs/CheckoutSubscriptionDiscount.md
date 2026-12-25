# CheckoutSubscriptionDiscount


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Tipo do desconto. | [optional] 
**value** | **int** | Valor do desconto, em centavos ou em percentual, conforme o tipo. | [optional] 
**cycles** | **int** | Ciclos com desconto, contando a adesão. | [optional] 
**internal_description** | **str** | Descrição interna do desconto. | [optional] 
**public_description** | **str** | Texto do desconto para o cliente. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_subscription_discount import CheckoutSubscriptionDiscount

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutSubscriptionDiscount from a JSON string
checkout_subscription_discount_instance = CheckoutSubscriptionDiscount.from_json(json)
# print the JSON string representation of the object
print(CheckoutSubscriptionDiscount.to_json())

# convert the object into a dict
checkout_subscription_discount_dict = checkout_subscription_discount_instance.to_dict()
# create an instance of CheckoutSubscriptionDiscount from a dict
checkout_subscription_discount_from_dict = CheckoutSubscriptionDiscount.from_dict(checkout_subscription_discount_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


