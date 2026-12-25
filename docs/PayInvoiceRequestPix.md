# PayInvoiceRequestPix

Pix da tentativa.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**expires_in** | **int** |  | [optional] 

## Example

```python
from payzu_gateway.models.pay_invoice_request_pix import PayInvoiceRequestPix

# TODO update the JSON string below
json = "{}"
# create an instance of PayInvoiceRequestPix from a JSON string
pay_invoice_request_pix_instance = PayInvoiceRequestPix.from_json(json)
# print the JSON string representation of the object
print(PayInvoiceRequestPix.to_json())

# convert the object into a dict
pay_invoice_request_pix_dict = pay_invoice_request_pix_instance.to_dict()
# create an instance of PayInvoiceRequestPix from a dict
pay_invoice_request_pix_from_dict = PayInvoiceRequestPix.from_dict(pay_invoice_request_pix_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


