# AccountCapabilities


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**credit_card** | [**AccountCapabilitiesCreditCard**](AccountCapabilitiesCreditCard.md) |  | 
**foreign_credit_card** | [**AccountCapabilitiesForeignCreditCard**](AccountCapabilitiesForeignCreditCard.md) |  | 
**pix** | [**UpdateCustomerRequestNotifications**](UpdateCustomerRequestNotifications.md) |  | 
**boleto** | [**UpdateCustomerRequestNotifications**](UpdateCustomerRequestNotifications.md) |  | 
**wallets** | [**AccountCapabilitiesWallets**](AccountCapabilitiesWallets.md) | Carteiras digitais disponíveis na conta. No sandbox, todas vêm desligadas. | 
**amount_range** | [**AccountCapabilitiesAmountRange**](AccountCapabilitiesAmountRange.md) |  | 

## Example

```python
from payzu_gateway.models.account_capabilities import AccountCapabilities

# TODO update the JSON string below
json = "{}"
# create an instance of AccountCapabilities from a JSON string
account_capabilities_instance = AccountCapabilities.from_json(json)
# print the JSON string representation of the object
print(AccountCapabilities.to_json())

# convert the object into a dict
account_capabilities_dict = account_capabilities_instance.to_dict()
# create an instance of AccountCapabilities from a dict
account_capabilities_from_dict = AccountCapabilities.from_dict(account_capabilities_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


