# RefundInvoiceRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cancels_subscription** | **bool** | Em faturas recorrentes, envie true para cancelar também a assinatura ou false para mantê-la. | [optional] 

## Example

```python
from payzu_gateway.models.refund_invoice_request import RefundInvoiceRequest

# TODO update the JSON string below
json = "{}"
# create an instance of RefundInvoiceRequest from a JSON string
refund_invoice_request_instance = RefundInvoiceRequest.from_json(json)
# print the JSON string representation of the object
print(RefundInvoiceRequest.to_json())

# convert the object into a dict
refund_invoice_request_dict = refund_invoice_request_instance.to_dict()
# create an instance of RefundInvoiceRequest from a dict
refund_invoice_request_from_dict = RefundInvoiceRequest.from_dict(refund_invoice_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


