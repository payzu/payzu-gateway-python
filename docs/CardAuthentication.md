# CardAuthentication


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | ID de uso único. Passe esse valor em savedAuthenticationId no SDK compatível. | 
**expires_in** | **int** | Prazo em segundos para autenticar a compra. A sessão vale 15 minutos. | 

## Example

```python
from payzu_gateway.models.card_authentication import CardAuthentication

# TODO update the JSON string below
json = "{}"
# create an instance of CardAuthentication from a JSON string
card_authentication_instance = CardAuthentication.from_json(json)
# print the JSON string representation of the object
print(CardAuthentication.to_json())

# convert the object into a dict
card_authentication_dict = card_authentication_instance.to_dict()
# create an instance of CardAuthentication from a dict
card_authentication_from_dict = CardAuthentication.from_dict(card_authentication_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


