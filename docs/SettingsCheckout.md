# SettingsCheckout


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**logo_url** | **str** |  | 
**brand_color** | **str** |  | 
**site_url** | **str** |  | 
**support** | [**SettingsCheckoutSupport**](SettingsCheckoutSupport.md) |  | 

## Example

```python
from payzu_gateway.models.settings_checkout import SettingsCheckout

# TODO update the JSON string below
json = "{}"
# create an instance of SettingsCheckout from a JSON string
settings_checkout_instance = SettingsCheckout.from_json(json)
# print the JSON string representation of the object
print(SettingsCheckout.to_json())

# convert the object into a dict
settings_checkout_dict = settings_checkout_instance.to_dict()
# create an instance of SettingsCheckout from a dict
settings_checkout_from_dict = SettingsCheckout.from_dict(settings_checkout_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


