# SettingsNotificationPause


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel** | **str** |  | 
**paused_at** | **str** |  | 
**reason** | **str** |  | 

## Example

```python
from payzu_gateway.models.settings_notification_pause import SettingsNotificationPause

# TODO update the JSON string below
json = "{}"
# create an instance of SettingsNotificationPause from a JSON string
settings_notification_pause_instance = SettingsNotificationPause.from_json(json)
# print the JSON string representation of the object
print(SettingsNotificationPause.to_json())

# convert the object into a dict
settings_notification_pause_dict = settings_notification_pause_instance.to_dict()
# create an instance of SettingsNotificationPause from a dict
settings_notification_pause_from_dict = SettingsNotificationPause.from_dict(settings_notification_pause_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


