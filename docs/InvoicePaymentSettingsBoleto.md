# InvoicePaymentSettingsBoleto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**due_days** | **int** |  | 

## Example

```python
from payzu_gateway.models.invoice_payment_settings_boleto import InvoicePaymentSettingsBoleto

# TODO update the JSON string below
json = "{}"
# create an instance of InvoicePaymentSettingsBoleto from a JSON string
invoice_payment_settings_boleto_instance = InvoicePaymentSettingsBoleto.from_json(json)
# print the JSON string representation of the object
print(InvoicePaymentSettingsBoleto.to_json())

# convert the object into a dict
invoice_payment_settings_boleto_dict = invoice_payment_settings_boleto_instance.to_dict()
# create an instance of InvoicePaymentSettingsBoleto from a dict
invoice_payment_settings_boleto_from_dict = InvoicePaymentSettingsBoleto.from_dict(invoice_payment_settings_boleto_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


