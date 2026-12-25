# WebhookDispute


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | ID da contestação. | 
**invoice** | [**WebhookDisputeInvoice**](WebhookDisputeInvoice.md) |  | 
**status** | **str** | Status da contestação: accepted ou defended neste evento. | [optional] 
**amount** | **int** | Valor contestado, em centavos. | [optional] 
**issued_at** | **datetime** | Data e hora em que o cliente contestou. | [optional] 
**defense_deadline** | **str** | Prazo para responder. | [optional] 
**created_at** | **datetime** | Data e hora da criação. | [optional] 
**updated_at** | **datetime** | Data e hora da última alteração. | [optional] 
**dispute** | [**WebhookDisputeDetail**](WebhookDisputeDetail.md) |  | [optional] 
**response** | [**WebhookDisputeResponse**](WebhookDisputeResponse.md) | Resposta enviada; nula sem resposta. | [optional] 

## Example

```python
from payzu_gateway.models.webhook_dispute import WebhookDispute

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookDispute from a JSON string
webhook_dispute_instance = WebhookDispute.from_json(json)
# print the JSON string representation of the object
print(WebhookDispute.to_json())

# convert the object into a dict
webhook_dispute_dict = webhook_dispute_instance.to_dict()
# create an instance of WebhookDispute from a dict
webhook_dispute_from_dict = WebhookDispute.from_dict(webhook_dispute_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


