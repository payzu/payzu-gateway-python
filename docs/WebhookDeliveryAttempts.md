# WebhookDeliveryAttempts


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** |  | 
**last_at** | **str** |  | 
**last_status_code** | **int** |  | 

## Example

```python
from payzu_gateway.models.webhook_delivery_attempts import WebhookDeliveryAttempts

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookDeliveryAttempts from a JSON string
webhook_delivery_attempts_instance = WebhookDeliveryAttempts.from_json(json)
# print the JSON string representation of the object
print(WebhookDeliveryAttempts.to_json())

# convert the object into a dict
webhook_delivery_attempts_dict = webhook_delivery_attempts_instance.to_dict()
# create an instance of WebhookDeliveryAttempts from a dict
webhook_delivery_attempts_from_dict = WebhookDeliveryAttempts.from_dict(webhook_delivery_attempts_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


