# WebhookSubscriptionBilling


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**anchor_at** | **datetime** | Data de referência dos ciclos. | 
**next_at** | **datetime** | Data do próximo ciclo; nula na assinatura cancelada. | 
**canceled_at** | **datetime** | Data e hora do cancelamento. | 
**renewal_failures** | **int** | Renovações seguidas que falharam. | 

## Example

```python
from payzu_gateway.models.webhook_subscription_billing import WebhookSubscriptionBilling

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookSubscriptionBilling from a JSON string
webhook_subscription_billing_instance = WebhookSubscriptionBilling.from_json(json)
# print the JSON string representation of the object
print(WebhookSubscriptionBilling.to_json())

# convert the object into a dict
webhook_subscription_billing_dict = webhook_subscription_billing_instance.to_dict()
# create an instance of WebhookSubscriptionBilling from a dict
webhook_subscription_billing_from_dict = WebhookSubscriptionBilling.from_dict(webhook_subscription_billing_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


