# CreatedSubscriptionCard


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**last_digits** | **str** |  | 
**expiration** | **str** |  | 
**holder_name** | **str** |  | 

## Example

```python
from payzu_gateway.models.created_subscription_card import CreatedSubscriptionCard

# TODO update the JSON string below
json = "{}"
# create an instance of CreatedSubscriptionCard from a JSON string
created_subscription_card_instance = CreatedSubscriptionCard.from_json(json)
# print the JSON string representation of the object
print(CreatedSubscriptionCard.to_json())

# convert the object into a dict
created_subscription_card_dict = created_subscription_card_instance.to_dict()
# create an instance of CreatedSubscriptionCard from a dict
created_subscription_card_from_dict = CreatedSubscriptionCard.from_dict(created_subscription_card_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


