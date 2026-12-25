# CreateInvoiceRequestPaymentSettings

Como a fatura pode ser paga.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**accepted_methods** | **List[str]** |  | 
**credit_card** | [**CreateInvoiceRequestPaymentSettingsCreditCard**](CreateInvoiceRequestPaymentSettingsCreditCard.md) |  | [optional] 
**boleto** | [**CreateInvoiceRequestPaymentSettingsBoleto**](CreateInvoiceRequestPaymentSettingsBoleto.md) |  | [optional] 

## Example

```python
from payzu_gateway.models.create_invoice_request_payment_settings import CreateInvoiceRequestPaymentSettings

# TODO update the JSON string below
json = "{}"
# create an instance of CreateInvoiceRequestPaymentSettings from a JSON string
create_invoice_request_payment_settings_instance = CreateInvoiceRequestPaymentSettings.from_json(json)
# print the JSON string representation of the object
print(CreateInvoiceRequestPaymentSettings.to_json())

# convert the object into a dict
create_invoice_request_payment_settings_dict = create_invoice_request_payment_settings_instance.to_dict()
# create an instance of CreateInvoiceRequestPaymentSettings from a dict
create_invoice_request_payment_settings_from_dict = CreateInvoiceRequestPaymentSettings.from_dict(create_invoice_request_payment_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


