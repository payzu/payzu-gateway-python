# CreatedSubscriptionCreditCard


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**card** | [**CreatedSubscriptionCard**](CreatedSubscriptionCard.md) |  | 

## Example

```python
from payzu_gateway.models.created_subscription_credit_card import CreatedSubscriptionCreditCard

# TODO update the JSON string below
json = "{}"
# create an instance of CreatedSubscriptionCreditCard from a JSON string
created_subscription_credit_card_instance = CreatedSubscriptionCreditCard.from_json(json)
# print the JSON string representation of the object
print(CreatedSubscriptionCreditCard.to_json())

# convert the object into a dict
created_subscription_credit_card_dict = created_subscription_credit_card_instance.to_dict()
# create an instance of CreatedSubscriptionCreditCard from a dict
created_subscription_credit_card_from_dict = CreatedSubscriptionCreditCard.from_dict(created_subscription_credit_card_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


