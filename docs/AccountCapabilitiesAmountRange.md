# AccountCapabilitiesAmountRange


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**min** | **int** |  | 
**max** | **int** |  | 

## Example

```python
from payzu_gateway.models.account_capabilities_amount_range import AccountCapabilitiesAmountRange

# TODO update the JSON string below
json = "{}"
# create an instance of AccountCapabilitiesAmountRange from a JSON string
account_capabilities_amount_range_instance = AccountCapabilitiesAmountRange.from_json(json)
# print the JSON string representation of the object
print(AccountCapabilitiesAmountRange.to_json())

# convert the object into a dict
account_capabilities_amount_range_dict = account_capabilities_amount_range_instance.to_dict()
# create an instance of AccountCapabilitiesAmountRange from a dict
account_capabilities_amount_range_from_dict = AccountCapabilitiesAmountRange.from_dict(account_capabilities_amount_range_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


