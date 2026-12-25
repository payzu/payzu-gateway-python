# InvoicePaymentSettingsCreditCardThreeDSecure


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** |  | 
**required** | **bool** |  | 

## Example

```python
from payzu_gateway.models.invoice_payment_settings_credit_card_three_d_secure import InvoicePaymentSettingsCreditCardThreeDSecure

# TODO update the JSON string below
json = "{}"
# create an instance of InvoicePaymentSettingsCreditCardThreeDSecure from a JSON string
invoice_payment_settings_credit_card_three_d_secure_instance = InvoicePaymentSettingsCreditCardThreeDSecure.from_json(json)
# print the JSON string representation of the object
print(InvoicePaymentSettingsCreditCardThreeDSecure.to_json())

# convert the object into a dict
invoice_payment_settings_credit_card_three_d_secure_dict = invoice_payment_settings_credit_card_three_d_secure_instance.to_dict()
# create an instance of InvoicePaymentSettingsCreditCardThreeDSecure from a dict
invoice_payment_settings_credit_card_three_d_secure_from_dict = InvoicePaymentSettingsCreditCardThreeDSecure.from_dict(invoice_payment_settings_credit_card_three_d_secure_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


