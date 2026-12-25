# CreatedSubscriptionCustomer


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**name** | **str** |  | 
**email** | **str** |  | 
**document** | **str** |  | 
**document_type** | **str** |  | 
**phone** | **str** |  | 

## Example

```python
from payzu_gateway.models.created_subscription_customer import CreatedSubscriptionCustomer

# TODO update the JSON string below
json = "{}"
# create an instance of CreatedSubscriptionCustomer from a JSON string
created_subscription_customer_instance = CreatedSubscriptionCustomer.from_json(json)
# print the JSON string representation of the object
print(CreatedSubscriptionCustomer.to_json())

# convert the object into a dict
created_subscription_customer_dict = created_subscription_customer_instance.to_dict()
# create an instance of CreatedSubscriptionCustomer from a dict
created_subscription_customer_from_dict = CreatedSubscriptionCustomer.from_dict(created_subscription_customer_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


