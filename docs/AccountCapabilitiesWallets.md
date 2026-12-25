# AccountCapabilitiesWallets

Carteiras digitais disponíveis na conta. No sandbox, todas vêm desligadas.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**apple_pay** | [**UpdateCustomerRequestNotifications**](UpdateCustomerRequestNotifications.md) | Apple Pay. | 
**google_pay** | [**UpdateCustomerRequestNotifications**](UpdateCustomerRequestNotifications.md) | Google Pay. | 
**samsung_pay** | [**UpdateCustomerRequestNotifications**](UpdateCustomerRequestNotifications.md) | Samsung Pay. | 

## Example

```python
from payzu_gateway.models.account_capabilities_wallets import AccountCapabilitiesWallets

# TODO update the JSON string below
json = "{}"
# create an instance of AccountCapabilitiesWallets from a JSON string
account_capabilities_wallets_instance = AccountCapabilitiesWallets.from_json(json)
# print the JSON string representation of the object
print(AccountCapabilitiesWallets.to_json())

# convert the object into a dict
account_capabilities_wallets_dict = account_capabilities_wallets_instance.to_dict()
# create an instance of AccountCapabilitiesWallets from a dict
account_capabilities_wallets_from_dict = AccountCapabilitiesWallets.from_dict(account_capabilities_wallets_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


