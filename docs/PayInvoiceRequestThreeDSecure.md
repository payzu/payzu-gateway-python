# PayInvoiceRequestThreeDSecure

Dados recebidos em Success após o banco autenticar o comprador.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cavv** | **str** |  | 
**xid** | **str** |  | [optional] 
**eci** | **str** |  | 
**version** | **str** |  | 
**reference_id** | **str** |  | [optional] 

## Example

```python
from payzu_gateway.models.pay_invoice_request_three_d_secure import PayInvoiceRequestThreeDSecure

# TODO update the JSON string below
json = "{}"
# create an instance of PayInvoiceRequestThreeDSecure from a JSON string
pay_invoice_request_three_d_secure_instance = PayInvoiceRequestThreeDSecure.from_json(json)
# print the JSON string representation of the object
print(PayInvoiceRequestThreeDSecure.to_json())

# convert the object into a dict
pay_invoice_request_three_d_secure_dict = pay_invoice_request_three_d_secure_instance.to_dict()
# create an instance of PayInvoiceRequestThreeDSecure from a dict
pay_invoice_request_three_d_secure_from_dict = PayInvoiceRequestThreeDSecure.from_dict(pay_invoice_request_three_d_secure_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


