# CheckoutSubscriptionGrace


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ends_at** | **str** | Fim da carência: o limite para pagar a fatura do ciclo. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_subscription_grace import CheckoutSubscriptionGrace

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutSubscriptionGrace from a JSON string
checkout_subscription_grace_instance = CheckoutSubscriptionGrace.from_json(json)
# print the JSON string representation of the object
print(CheckoutSubscriptionGrace.to_json())

# convert the object into a dict
checkout_subscription_grace_dict = checkout_subscription_grace_instance.to_dict()
# create an instance of CheckoutSubscriptionGrace from a dict
checkout_subscription_grace_from_dict = CheckoutSubscriptionGrace.from_dict(checkout_subscription_grace_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


