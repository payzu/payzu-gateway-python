# CreatedSubscriptionBilling


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**anchor_at** | **str** |  | 
**next_at** | **str** |  | 
**canceled_at** | **str** |  | 

## Example

```python
from payzu_gateway.models.created_subscription_billing import CreatedSubscriptionBilling

# TODO update the JSON string below
json = "{}"
# create an instance of CreatedSubscriptionBilling from a JSON string
created_subscription_billing_instance = CreatedSubscriptionBilling.from_json(json)
# print the JSON string representation of the object
print(CreatedSubscriptionBilling.to_json())

# convert the object into a dict
created_subscription_billing_dict = created_subscription_billing_instance.to_dict()
# create an instance of CreatedSubscriptionBilling from a dict
created_subscription_billing_from_dict = CreatedSubscriptionBilling.from_dict(created_subscription_billing_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


