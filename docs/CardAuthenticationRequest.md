# CardAuthenticationRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**amount** | **int** | Valor final da compra em centavos de real. Para R$ 100,00, envie 10000. | 
**external_reference** | **str** | Referência do pedido. Use o mesmo valor na fatura. | 

## Example

```python
from payzu_gateway.models.card_authentication_request import CardAuthenticationRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CardAuthenticationRequest from a JSON string
card_authentication_request_instance = CardAuthenticationRequest.from_json(json)
# print the JSON string representation of the object
print(CardAuthenticationRequest.to_json())

# convert the object into a dict
card_authentication_request_dict = card_authentication_request_instance.to_dict()
# create an instance of CardAuthenticationRequest from a dict
card_authentication_request_from_dict = CardAuthenticationRequest.from_dict(card_authentication_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


