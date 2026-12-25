# CreateCardTokenRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**number** | **str** | Número do cartão. | 
**holder_name** | **str** | Nome impresso no cartão. | 
**expiration_month** | **int** | Mês de validade do cartão. | 
**expiration_year** | **int** | Ano de validade do cartão. | 
**cvv** | **str** | Código de segurança do cartão. | 
**holder_document** | **str** | CPF ou CNPJ do titular do cartão. | [optional] 

## Example

```python
from payzu_gateway.models.create_card_token_request import CreateCardTokenRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateCardTokenRequest from a JSON string
create_card_token_request_instance = CreateCardTokenRequest.from_json(json)
# print the JSON string representation of the object
print(CreateCardTokenRequest.to_json())

# convert the object into a dict
create_card_token_request_dict = create_card_token_request_instance.to_dict()
# create an instance of CreateCardTokenRequest from a dict
create_card_token_request_from_dict = CreateCardTokenRequest.from_dict(create_card_token_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


