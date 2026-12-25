# CheckoutPaymentLinkPaymentSettings

Como a fatura pode ser paga.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**accepted_methods** | **List[str]** | Meios aceitos. | [optional] 
**credit_card** | [**CreateInvoiceRequestPaymentSettingsCreditCard**](CreateInvoiceRequestPaymentSettingsCreditCard.md) | Regras do cartão; nulo sem cartão. | [optional] 
**boleto** | [**CreateInvoiceRequestPaymentSettingsBoleto**](CreateInvoiceRequestPaymentSettingsBoleto.md) | Regras de emissão do boleto; nulo sem boleto. | [optional] 

## Example

```python
from payzu_gateway.models.checkout_payment_link_payment_settings import CheckoutPaymentLinkPaymentSettings

# TODO update the JSON string below
json = "{}"
# create an instance of CheckoutPaymentLinkPaymentSettings from a JSON string
checkout_payment_link_payment_settings_instance = CheckoutPaymentLinkPaymentSettings.from_json(json)
# print the JSON string representation of the object
print(CheckoutPaymentLinkPaymentSettings.to_json())

# convert the object into a dict
checkout_payment_link_payment_settings_dict = checkout_payment_link_payment_settings_instance.to_dict()
# create an instance of CheckoutPaymentLinkPaymentSettings from a dict
checkout_payment_link_payment_settings_from_dict = CheckoutPaymentLinkPaymentSettings.from_dict(checkout_payment_link_payment_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


