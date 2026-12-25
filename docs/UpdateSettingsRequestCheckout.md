# UpdateSettingsRequestCheckout

Marca da conta na página de pagamento e nos e-mails; no PATCH só os campos enviados mudam.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**logo_url** | **str** |  | [optional] 
**brand_color** | **str** |  | [optional] 
**site_url** | **str** |  | [optional] 
**support** | [**UpdateSettingsRequestCheckoutSupport**](UpdateSettingsRequestCheckoutSupport.md) |  | [optional] 

## Example

```python
from payzu_gateway.models.update_settings_request_checkout import UpdateSettingsRequestCheckout

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateSettingsRequestCheckout from a JSON string
update_settings_request_checkout_instance = UpdateSettingsRequestCheckout.from_json(json)
# print the JSON string representation of the object
print(UpdateSettingsRequestCheckout.to_json())

# convert the object into a dict
update_settings_request_checkout_dict = update_settings_request_checkout_instance.to_dict()
# create an instance of UpdateSettingsRequestCheckout from a dict
update_settings_request_checkout_from_dict = UpdateSettingsRequestCheckout.from_dict(update_settings_request_checkout_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


