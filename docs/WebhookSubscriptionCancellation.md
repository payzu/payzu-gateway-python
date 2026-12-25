# WebhookSubscriptionCancellation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reason** | **str** | Motivo do cancelamento. | 
**note** | **str** | Observação do cancelamento. | 

## Example

```python
from payzu_gateway.models.webhook_subscription_cancellation import WebhookSubscriptionCancellation

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookSubscriptionCancellation from a JSON string
webhook_subscription_cancellation_instance = WebhookSubscriptionCancellation.from_json(json)
# print the JSON string representation of the object
print(WebhookSubscriptionCancellation.to_json())

# convert the object into a dict
webhook_subscription_cancellation_dict = webhook_subscription_cancellation_instance.to_dict()
# create an instance of WebhookSubscriptionCancellation from a dict
webhook_subscription_cancellation_from_dict = WebhookSubscriptionCancellation.from_dict(webhook_subscription_cancellation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


