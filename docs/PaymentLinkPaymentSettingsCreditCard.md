# PaymentLinkPaymentSettingsCreditCard


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**max_installments** | **int** |  | 

## Example

```python
from payzu_gateway.models.payment_link_payment_settings_credit_card import PaymentLinkPaymentSettingsCreditCard

# TODO update the JSON string below
json = "{}"
# create an instance of PaymentLinkPaymentSettingsCreditCard from a JSON string
payment_link_payment_settings_credit_card_instance = PaymentLinkPaymentSettingsCreditCard.from_json(json)
# print the JSON string representation of the object
print(PaymentLinkPaymentSettingsCreditCard.to_json())

# convert the object into a dict
payment_link_payment_settings_credit_card_dict = payment_link_payment_settings_credit_card_instance.to_dict()
# create an instance of PaymentLinkPaymentSettingsCreditCard from a dict
payment_link_payment_settings_credit_card_from_dict = PaymentLinkPaymentSettingsCreditCard.from_dict(payment_link_payment_settings_credit_card_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


