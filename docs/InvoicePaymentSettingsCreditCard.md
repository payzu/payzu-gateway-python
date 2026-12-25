# InvoicePaymentSettingsCreditCard


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**max_installments** | **int** |  | 
**three_d_secure** | [**InvoicePaymentSettingsCreditCardThreeDSecure**](InvoicePaymentSettingsCreditCardThreeDSecure.md) |  | 

## Example

```python
from payzu_gateway.models.invoice_payment_settings_credit_card import InvoicePaymentSettingsCreditCard

# TODO update the JSON string below
json = "{}"
# create an instance of InvoicePaymentSettingsCreditCard from a JSON string
invoice_payment_settings_credit_card_instance = InvoicePaymentSettingsCreditCard.from_json(json)
# print the JSON string representation of the object
print(InvoicePaymentSettingsCreditCard.to_json())

# convert the object into a dict
invoice_payment_settings_credit_card_dict = invoice_payment_settings_credit_card_instance.to_dict()
# create an instance of InvoicePaymentSettingsCreditCard from a dict
invoice_payment_settings_credit_card_from_dict = InvoicePaymentSettingsCreditCard.from_dict(invoice_payment_settings_credit_card_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


