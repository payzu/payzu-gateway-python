# CheckoutSubscriptionCard

Dados do cartão usado na operação.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | ID do cartão salvo. | [optional] 
**last_digits** | **str** | Últimos quatro dígitos do cartão. | [optional] 
**expiration** | **str** | Validade do cartão. | [optional] 
**holder_name** | **str** | Nome impresso no cartão. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_subscription_card import CheckoutSubscriptionCard

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutSubscriptionCard from a JSON string
checkout_subscription_card_instance = CheckoutSubscriptionCard.from_json(json)
# print the JSON string representation of the object
print(CheckoutSubscriptionCard.to_json())

# convert the object into a dict
checkout_subscription_card_dict = checkout_subscription_card_instance.to_dict()
# create an instance of CheckoutSubscriptionCard from a dict
checkout_subscription_card_from_dict = CheckoutSubscriptionCard.from_dict(checkout_subscription_card_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


