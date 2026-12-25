# WebhookDeliveryEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**type** | **str** |  | 

## Example

```python
from payzu_gateway.models.webhook_delivery_event import WebhookDeliveryEvent

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookDeliveryEvent from a JSON string
webhook_delivery_event_instance = WebhookDeliveryEvent.from_json(json)
# print the JSON string representation of the object
print(WebhookDeliveryEvent.to_json())

# convert the object into a dict
webhook_delivery_event_dict = webhook_delivery_event_instance.to_dict()
# create an instance of WebhookDeliveryEvent from a dict
webhook_delivery_event_from_dict = WebhookDeliveryEvent.from_dict(webhook_delivery_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


