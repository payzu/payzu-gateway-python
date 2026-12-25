# CreateInvoiceRequestPaymentSettingsBoleto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**due_days** | **int** |  | [optional] 

## Example

```python
from payzu_gateway.models.create_invoice_request_payment_settings_boleto import CreateInvoiceRequestPaymentSettingsBoleto

# TODO update the JSON string below
json = "{}"
# create an instance of CreateInvoiceRequestPaymentSettingsBoleto from a JSON string
create_invoice_request_payment_settings_boleto_instance = CreateInvoiceRequestPaymentSettingsBoleto.from_json(json)
# print the JSON string representation of the object
print(CreateInvoiceRequestPaymentSettingsBoleto.to_json())

# convert the object into a dict
create_invoice_request_payment_settings_boleto_dict = create_invoice_request_payment_settings_boleto_instance.to_dict()
# create an instance of CreateInvoiceRequestPaymentSettingsBoleto from a dict
create_invoice_request_payment_settings_boleto_from_dict = CreateInvoiceRequestPaymentSettingsBoleto.from_dict(create_invoice_request_payment_settings_boleto_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


