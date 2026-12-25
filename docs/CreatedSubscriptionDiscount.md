# CreatedSubscriptionDiscount


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | 
**value** | **int** |  | 
**cycles** | **int** |  | 
**internal_description** | **str** |  | 
**public_description** | **str** |  | 

## Example

```python
from payzu_gateway.models.created_subscription_discount import CreatedSubscriptionDiscount

# TODO update the JSON string below
json = "{}"
# create an instance of CreatedSubscriptionDiscount from a JSON string
created_subscription_discount_instance = CreatedSubscriptionDiscount.from_json(json)
# print the JSON string representation of the object
print(CreatedSubscriptionDiscount.to_json())

# convert the object into a dict
created_subscription_discount_dict = created_subscription_discount_instance.to_dict()
# create an instance of CreatedSubscriptionDiscount from a dict
created_subscription_discount_from_dict = CreatedSubscriptionDiscount.from_dict(created_subscription_discount_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


