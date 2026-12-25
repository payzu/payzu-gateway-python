# CreatedSubscriptionCancellation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reason** | **str** |  | 
**note** | **str** |  | 

## Example

```python
from payzu_gateway.models.created_subscription_cancellation import CreatedSubscriptionCancellation

# TODO update the JSON string below
json = "{}"
# create an instance of CreatedSubscriptionCancellation from a JSON string
created_subscription_cancellation_instance = CreatedSubscriptionCancellation.from_json(json)
# print the JSON string representation of the object
print(CreatedSubscriptionCancellation.to_json())

# convert the object into a dict
created_subscription_cancellation_dict = created_subscription_cancellation_instance.to_dict()
# create an instance of CreatedSubscriptionCancellation from a dict
created_subscription_cancellation_from_dict = CreatedSubscriptionCancellation.from_dict(created_subscription_cancellation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


