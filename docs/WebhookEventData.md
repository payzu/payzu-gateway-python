# WebhookEventData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**invoice** | [**WebhookInvoice**](WebhookInvoice.md) |  | [optional] 
**amount** | **int** | Valor da assinatura depois da alteração, em centavos. | [optional] 
**status** | **str** |  | [optional] 
**payment_id** | **str** | ID do pagamento que quitou a fatura. | [optional] 
**failure_code** | **str** | Código da recusa. | [optional] 
**refund_id** | **str** | ID do estorno. | [optional] 
**reason** | **str** | Motivo da recusa. | [optional] 
**method** | **str** | Meio de pagamento. Vem só no pagamento aprovado na própria chamada. | [optional] 
**subscription** | [**WebhookSubscription**](WebhookSubscription.md) |  | [optional] 
**dispute** | [**WebhookDispute**](WebhookDispute.md) |  | [optional] 
**dispute_id** | **str** | ID da contestação, o mesmo de dispute.id. | [optional] 
**action** | **str** | Resposta dada à contestação. | [optional] 
**payment_link_id** | **str** | ID do link de pagamento. | [optional] 
**endpoint_id** | **str** | ID do webhook testado. | [optional] 

## Example

```python
from payzu_gateway.models.webhook_event_data import WebhookEventData

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookEventData from a JSON string
webhook_event_data_instance = WebhookEventData.from_json(json)
# print the JSON string representation of the object
print(WebhookEventData.to_json())

# convert the object into a dict
webhook_event_data_dict = webhook_event_data_instance.to_dict()
# create an instance of WebhookEventData from a dict
webhook_event_data_from_dict = WebhookEventData.from_dict(webhook_event_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


