# WebhookSubscriptionCreditCard


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**card** | [**WebhookSubscriptionCard**](WebhookSubscriptionCard.md) | Dados do cartão usado na operação. | 

## Example

```python
from payzu_gateway.models.webhook_subscription_credit_card import WebhookSubscriptionCreditCard

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookSubscriptionCreditCard from a JSON string
webhook_subscription_credit_card_instance = WebhookSubscriptionCreditCard.from_json(json)
# print the JSON string representation of the object
print(WebhookSubscriptionCreditCard.to_json())

# convert the object into a dict
webhook_subscription_credit_card_dict = webhook_subscription_credit_card_instance.to_dict()
# create an instance of WebhookSubscriptionCreditCard from a dict
webhook_subscription_credit_card_from_dict = WebhookSubscriptionCreditCard.from_dict(webhook_subscription_credit_card_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


