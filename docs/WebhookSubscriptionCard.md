# WebhookSubscriptionCard

Dados do cartão usado na operação.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | ID do cartão salvo; nulo quando o cartão não ficou salvo. | 
**brand** | **str** | Bandeira do cartão. | 
**last_digits** | **str** | Últimos quatro dígitos do cartão. | 
**holder_name** | **str** | Nome impresso no cartão. | 

## Example

```python
from payzu_gateway.models.webhook_subscription_card import WebhookSubscriptionCard

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookSubscriptionCard from a JSON string
webhook_subscription_card_instance = WebhookSubscriptionCard.from_json(json)
# print the JSON string representation of the object
print(WebhookSubscriptionCard.to_json())

# convert the object into a dict
webhook_subscription_card_dict = webhook_subscription_card_instance.to_dict()
# create an instance of WebhookSubscriptionCard from a dict
webhook_subscription_card_from_dict = WebhookSubscriptionCard.from_dict(webhook_subscription_card_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


