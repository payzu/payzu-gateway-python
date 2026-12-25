# WebhookDeliveryPage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[WebhookDelivery]**](WebhookDelivery.md) |  | 
**next_cursor** | **str** |  | 

## Example

```python
from payzu_gateway.models.webhook_delivery_page import WebhookDeliveryPage

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookDeliveryPage from a JSON string
webhook_delivery_page_instance = WebhookDeliveryPage.from_json(json)
# print the JSON string representation of the object
print(WebhookDeliveryPage.to_json())

# convert the object into a dict
webhook_delivery_page_dict = webhook_delivery_page_instance.to_dict()
# create an instance of WebhookDeliveryPage from a dict
webhook_delivery_page_from_dict = WebhookDeliveryPage.from_dict(webhook_delivery_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


