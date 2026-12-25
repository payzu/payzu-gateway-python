# AccountCapabilitiesCreditCard


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** |  | 
**access** | **str** |  | 
**antifraud_required** | **bool** |  | 
**antifraud** | [**InvoicePaymentSettingsCreditCardThreeDSecure**](InvoicePaymentSettingsCreditCardThreeDSecure.md) |  | 
**three_d_secure** | [**InvoicePaymentSettingsCreditCardThreeDSecure**](InvoicePaymentSettingsCreditCardThreeDSecure.md) |  | 
**silent_order_post** | [**UpdateCustomerRequestNotifications**](UpdateCustomerRequestNotifications.md) | Disponibilidade da tokenização na adquirente para a conta. | 

## Example

```python
from payzu_gateway.models.account_capabilities_credit_card import AccountCapabilitiesCreditCard

# TODO update the JSON string below
json = "{}"
# create an instance of AccountCapabilitiesCreditCard from a JSON string
account_capabilities_credit_card_instance = AccountCapabilitiesCreditCard.from_json(json)
# print the JSON string representation of the object
print(AccountCapabilitiesCreditCard.to_json())

# convert the object into a dict
account_capabilities_credit_card_dict = account_capabilities_credit_card_instance.to_dict()
# create an instance of AccountCapabilitiesCreditCard from a dict
account_capabilities_credit_card_from_dict = AccountCapabilitiesCreditCard.from_dict(account_capabilities_credit_card_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


