# CheckoutSubscriptionCancellation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reason** | **str** | Motivo do cancelamento. | [optional] 
**note** | **str** | Observação do cancelamento. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_subscription_cancellation import CheckoutSubscriptionCancellation

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutSubscriptionCancellation from a JSON string
checkout_subscription_cancellation_instance = CheckoutSubscriptionCancellation.from_json(json)
# print the JSON string representation of the object
print(CheckoutSubscriptionCancellation.to_json())

# convert the object into a dict
checkout_subscription_cancellation_dict = checkout_subscription_cancellation_instance.to_dict()
# create an instance of CheckoutSubscriptionCancellation from a dict
checkout_subscription_cancellation_from_dict = CheckoutSubscriptionCancellation.from_dict(checkout_subscription_cancellation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


