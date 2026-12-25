# WebhookDisputeResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**action** | **str** | accept (aceite) ou defend (defesa). | 
**note** | **str** | Justificativa da defesa. | 
**file_name** | **str** | Nome do arquivo da defesa. | 
**sent_at** | **datetime** | Data e hora do envio. | 

## Example

```python
from payzu_gateway.models.webhook_dispute_response import WebhookDisputeResponse

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookDisputeResponse from a JSON string
webhook_dispute_response_instance = WebhookDisputeResponse.from_json(json)
# print the JSON string representation of the object
print(WebhookDisputeResponse.to_json())

# convert the object into a dict
webhook_dispute_response_dict = webhook_dispute_response_instance.to_dict()
# create an instance of WebhookDisputeResponse from a dict
webhook_dispute_response_from_dict = WebhookDisputeResponse.from_dict(webhook_dispute_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


