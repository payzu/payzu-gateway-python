# WebhookDisputeDetail


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | Código do motivo na bandeira. | 
**description** | **str** | Explicação do problema encontrado pela API. | 

## Example

```python
from payzu_gateway.models.webhook_dispute_detail import WebhookDisputeDetail

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookDisputeDetail from a JSON string
webhook_dispute_detail_instance = WebhookDisputeDetail.from_json(json)
# print the JSON string representation of the object
print(WebhookDisputeDetail.to_json())

# convert the object into a dict
webhook_dispute_detail_dict = webhook_dispute_detail_instance.to_dict()
# create an instance of WebhookDisputeDetail from a dict
webhook_dispute_detail_from_dict = WebhookDisputeDetail.from_dict(webhook_dispute_detail_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


