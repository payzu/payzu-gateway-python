# InvoicePaymentSettings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**accepted_methods** | **List[str]** |  | 
**credit_card** | [**InvoicePaymentSettingsCreditCard**](InvoicePaymentSettingsCreditCard.md) |  | 
**boleto** | [**InvoicePaymentSettingsBoleto**](InvoicePaymentSettingsBoleto.md) |  | 

## Example

```python
from payzu_gateway.models.invoice_payment_settings import InvoicePaymentSettings

# TODO update the JSON string below
json = "{}"
# create an instance of InvoicePaymentSettings from a JSON string
invoice_payment_settings_instance = InvoicePaymentSettings.from_json(json)
# print the JSON string representation of the object
print(InvoicePaymentSettings.to_json())

# convert the object into a dict
invoice_payment_settings_dict = invoice_payment_settings_instance.to_dict()
# create an instance of InvoicePaymentSettings from a dict
invoice_payment_settings_from_dict = InvoicePaymentSettings.from_dict(invoice_payment_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


