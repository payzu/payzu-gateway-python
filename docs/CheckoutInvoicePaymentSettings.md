# CheckoutInvoicePaymentSettings

Como a fatura pode ser paga.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**accepted_methods** | **List[str]** | Meios aceitos. | [optional] 
**credit_card** | [**CheckoutInvoicePaymentSettingsCreditCard**](CheckoutInvoicePaymentSettingsCreditCard.md) | Regras do cartão; nulo sem cartão. | [optional] 
**boleto** | [**CreateInvoiceRequestPaymentSettingsBoleto**](CreateInvoiceRequestPaymentSettingsBoleto.md) | Regras de emissão do boleto na fatura. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_invoice_payment_settings import CheckoutInvoicePaymentSettings

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutInvoicePaymentSettings from a JSON string
checkout_invoice_payment_settings_instance = CheckoutInvoicePaymentSettings.from_json(json)
# print the JSON string representation of the object
print(CheckoutInvoicePaymentSettings.to_json())

# convert the object into a dict
checkout_invoice_payment_settings_dict = checkout_invoice_payment_settings_instance.to_dict()
# create an instance of CheckoutInvoicePaymentSettings from a dict
checkout_invoice_payment_settings_from_dict = CheckoutInvoicePaymentSettings.from_dict(checkout_invoice_payment_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


