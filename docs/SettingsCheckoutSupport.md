# SettingsCheckoutSupport


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**whatsapp** | **str** |  | 
**email** | **str** |  | 
**phone** | **str** |  | 

## Example

```python
from payzu_gateway.models.settings_checkout_support import SettingsCheckoutSupport

# TODO update the JSON string below
json = "{}"
# create an instance of SettingsCheckoutSupport from a JSON string
settings_checkout_support_instance = SettingsCheckoutSupport.from_json(json)
# print the JSON string representation of the object
print(SettingsCheckoutSupport.to_json())

# convert the object into a dict
settings_checkout_support_dict = settings_checkout_support_instance.to_dict()
# create an instance of SettingsCheckoutSupport from a dict
settings_checkout_support_from_dict = SettingsCheckoutSupport.from_dict(settings_checkout_support_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


