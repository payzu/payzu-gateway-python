# Account


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**account_number** | **str** |  | 
**status** | **str** |  | 
**checkout_key** | **str** |  | 
**display_name** | **str** |  | 
**subscriptions_activated_at** | **datetime** |  | 
**capabilities** | [**AccountCapabilities**](AccountCapabilities.md) |  | 
**environment** | **str** | Ambiente da conta. | 

## Example

```python
from payzu_gateway.models.account import Account

# TODO update the JSON string below
json = "{}"
# create an instance of Account from a JSON string
account_instance = Account.from_json(json)
# print the JSON string representation of the object
print(Account.to_json())

# convert the object into a dict
account_dict = account_instance.to_dict()
# create an instance of Account from a dict
account_from_dict = Account.from_dict(account_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


