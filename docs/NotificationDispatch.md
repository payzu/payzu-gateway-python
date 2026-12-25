# NotificationDispatch


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**moment** | **str** |  | 
**channel** | **str** |  | 
**status** | **str** |  | 
**scheduled_at** | **str** |  | 
**sent_at** | **str** |  | 
**failure_reason** | **str** |  | 

## Example

```python
from payzu_gateway.models.notification_dispatch import NotificationDispatch

# TODO update the JSON string below
json = "{}"
# create an instance of NotificationDispatch from a JSON string
notification_dispatch_instance = NotificationDispatch.from_json(json)
# print the JSON string representation of the object
print(NotificationDispatch.to_json())

# convert the object into a dict
notification_dispatch_dict = notification_dispatch_instance.to_dict()
# create an instance of NotificationDispatch from a dict
notification_dispatch_from_dict = NotificationDispatch.from_dict(notification_dispatch_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


