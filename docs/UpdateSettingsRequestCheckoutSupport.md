# UpdateSettingsRequestCheckoutSupport


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**whatsapp** | **str** |  | [optional] 
**email** | **str** |  | [optional] 
**phone** | **str** |  | [optional] 

## Example

```python
from payzu_gateway.models.update_settings_request_checkout_support import UpdateSettingsRequestCheckoutSupport

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateSettingsRequestCheckoutSupport from a JSON string
update_settings_request_checkout_support_instance = UpdateSettingsRequestCheckoutSupport.from_json(json)
# print the JSON string representation of the object
print(UpdateSettingsRequestCheckoutSupport.to_json())

# convert the object into a dict
update_settings_request_checkout_support_dict = update_settings_request_checkout_support_instance.to_dict()
# create an instance of UpdateSettingsRequestCheckoutSupport from a dict
update_settings_request_checkout_support_from_dict = UpdateSettingsRequestCheckoutSupport.from_dict(update_settings_request_checkout_support_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


