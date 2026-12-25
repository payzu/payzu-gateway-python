# PaymentLinkPaymentSettings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**accepted_methods** | **List[str]** |  | 
**credit_card** | [**PaymentLinkPaymentSettingsCreditCard**](PaymentLinkPaymentSettingsCreditCard.md) |  | 
**boleto** | [**InvoicePaymentSettingsBoleto**](InvoicePaymentSettingsBoleto.md) |  | 

## Example

```python
from payzu_gateway.models.payment_link_payment_settings import PaymentLinkPaymentSettings

# TODO update the JSON string below
json = "{}"
# create an instance of PaymentLinkPaymentSettings from a JSON string
payment_link_payment_settings_instance = PaymentLinkPaymentSettings.from_json(json)
# print the JSON string representation of the object
print(PaymentLinkPaymentSettings.to_json())

# convert the object into a dict
payment_link_payment_settings_dict = payment_link_payment_settings_instance.to_dict()
# create an instance of PaymentLinkPaymentSettings from a dict
payment_link_payment_settings_from_dict = PaymentLinkPaymentSettings.from_dict(payment_link_payment_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


