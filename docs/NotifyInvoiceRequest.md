# NotifyInvoiceRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel** | **str** | Use sms para enviar por mensagem de texto ou email para enviar por e-mail. | [optional] 

## Example

```python
from payzu_gateway.models.notify_invoice_request import NotifyInvoiceRequest

# TODO update the JSON string below
json = "{}"
# create an instance of NotifyInvoiceRequest from a JSON string
notify_invoice_request_instance = NotifyInvoiceRequest.from_json(json)
# print the JSON string representation of the object
print(NotifyInvoiceRequest.to_json())

# convert the object into a dict
notify_invoice_request_dict = notify_invoice_request_instance.to_dict()
# create an instance of NotifyInvoiceRequest from a dict
notify_invoice_request_from_dict = NotifyInvoiceRequest.from_dict(notify_invoice_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


