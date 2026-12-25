# WebhookSubscriptionGrace


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**started_at** | **datetime** | Início da carência. | 
**ends_at** | **datetime** | Fim da carência: o limite para pagar a fatura do ciclo. | 

## Example

```python
from payzu_gateway.models.webhook_subscription_grace import WebhookSubscriptionGrace

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookSubscriptionGrace from a JSON string
webhook_subscription_grace_instance = WebhookSubscriptionGrace.from_json(json)
# print the JSON string representation of the object
print(WebhookSubscriptionGrace.to_json())

# convert the object into a dict
webhook_subscription_grace_dict = webhook_subscription_grace_instance.to_dict()
# create an instance of WebhookSubscriptionGrace from a dict
webhook_subscription_grace_from_dict = WebhookSubscriptionGrace.from_dict(webhook_subscription_grace_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


