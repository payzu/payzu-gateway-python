# CancelPaymentLinkRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**note** | **str** | Observação sobre o cancelamento do link, com até 255 caracteres. | [optional] 

## Example

```python
from payzu_gateway.models.cancel_payment_link_request import CancelPaymentLinkRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CancelPaymentLinkRequest from a JSON string
cancel_payment_link_request_instance = CancelPaymentLinkRequest.from_json(json)
# print the JSON string representation of the object
print(CancelPaymentLinkRequest.to_json())

# convert the object into a dict
cancel_payment_link_request_dict = cancel_payment_link_request_instance.to_dict()
# create an instance of CancelPaymentLinkRequest from a dict
cancel_payment_link_request_from_dict = CancelPaymentLinkRequest.from_dict(cancel_payment_link_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


