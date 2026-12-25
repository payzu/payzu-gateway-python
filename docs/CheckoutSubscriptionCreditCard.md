# CheckoutSubscriptionCreditCard


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**card** | [**CheckoutSubscriptionCard**](CheckoutSubscriptionCard.md) | Dados do cartão usado na operação. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_subscription_credit_card import CheckoutSubscriptionCreditCard

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutSubscriptionCreditCard from a JSON string
checkout_subscription_credit_card_instance = CheckoutSubscriptionCreditCard.from_json(json)
# print the JSON string representation of the object
print(CheckoutSubscriptionCreditCard.to_json())

# convert the object into a dict
checkout_subscription_credit_card_dict = checkout_subscription_credit_card_instance.to_dict()
# create an instance of CheckoutSubscriptionCreditCard from a dict
checkout_subscription_credit_card_from_dict = CheckoutSubscriptionCreditCard.from_dict(checkout_subscription_credit_card_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


