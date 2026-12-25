# AccountCapabilitiesForeignCreditCard


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** |  | 
**antifraud** | [**InvoicePaymentSettingsCreditCardThreeDSecure**](InvoicePaymentSettingsCreditCardThreeDSecure.md) |  | 
**three_d_secure** | [**InvoicePaymentSettingsCreditCardThreeDSecure**](InvoicePaymentSettingsCreditCardThreeDSecure.md) |  | 

## Example

```python
from payzu_gateway.models.account_capabilities_foreign_credit_card import AccountCapabilitiesForeignCreditCard

# TODO update the JSON string below
json = "{}"
# create an instance of AccountCapabilitiesForeignCreditCard from a JSON string
account_capabilities_foreign_credit_card_instance = AccountCapabilitiesForeignCreditCard.from_json(json)
# print the JSON string representation of the object
print(AccountCapabilitiesForeignCreditCard.to_json())

# convert the object into a dict
account_capabilities_foreign_credit_card_dict = account_capabilities_foreign_credit_card_instance.to_dict()
# create an instance of AccountCapabilitiesForeignCreditCard from a dict
account_capabilities_foreign_credit_card_from_dict = AccountCapabilitiesForeignCreditCard.from_dict(account_capabilities_foreign_credit_card_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


