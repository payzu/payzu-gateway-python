# WebhookDelivery


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**endpoint_id** | **str** |  | 
**event_id** | **str** |  | 
**event_type** | **str** |  | 
**event** | [**WebhookDeliveryEvent**](WebhookDeliveryEvent.md) |  | 
**status** | **str** |  | 
**attempts** | [**WebhookDeliveryAttempts**](WebhookDeliveryAttempts.md) |  | 
**next_attempt_at** | **str** |  | 
**last_attempt_at** | **str** |  | 
**last_status_code** | **int** |  | 
**last_error** | **str** |  | 
**delivered_at** | **str** |  | 
**created_at** | **str** |  | 
**updated_at** | **str** |  | 

## Example

```python
from payzu_gateway.models.webhook_delivery import WebhookDelivery

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookDelivery from a JSON string
webhook_delivery_instance = WebhookDelivery.from_json(json)
# print the JSON string representation of the object
print(WebhookDelivery.to_json())

# convert the object into a dict
webhook_delivery_dict = webhook_delivery_instance.to_dict()
# create an instance of WebhookDelivery from a dict
webhook_delivery_from_dict = WebhookDelivery.from_dict(webhook_delivery_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


