# WebhookSubscriptionPreviousCancellation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**canceled_at** | **datetime** | Data e hora do cancelamento. | 
**reason** | **str** | Motivo do cancelamento. | 
**note** | **str** | Observação do cancelamento. | 
**reactivated_at** | **datetime** | Data e hora em que a assinatura voltou a active. | 

## Example

```python
from payzu_gateway.models.webhook_subscription_previous_cancellation import WebhookSubscriptionPreviousCancellation

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookSubscriptionPreviousCancellation from a JSON string
webhook_subscription_previous_cancellation_instance = WebhookSubscriptionPreviousCancellation.from_json(json)
# print the JSON string representation of the object
print(WebhookSubscriptionPreviousCancellation.to_json())

# convert the object into a dict
webhook_subscription_previous_cancellation_dict = webhook_subscription_previous_cancellation_instance.to_dict()
# create an instance of WebhookSubscriptionPreviousCancellation from a dict
webhook_subscription_previous_cancellation_from_dict = WebhookSubscriptionPreviousCancellation.from_dict(webhook_subscription_previous_cancellation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


