# SaveCustomerCardRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**card_token** | **str** | Token do cartão, gerado com a chave de checkout ou pelo script de tokenização. | [optional] 
**card** | [**SaveCustomerCardRequestCard**](SaveCustomerCardRequestCard.md) | Dados do cartão, no lugar de card_token. | [optional] 
**provider_card_token** | **str** | CardToken permanente, emitido pela tokenização na adquirente na sessão criada com tokenize&#x3D;true. Mutuamente exclusivo com card_token e card. | [optional] 
**last_digits** | **str** | Últimos 4 dígitos do cartão. Obrigatório ao salvar via provider_card_token. | [optional] 
**bin** | **str** | 6 primeiros dígitos (BIN) retornados pela tokenização na adquirente. | [optional] 
**brand** | **str** | Bandeira do cartão (ex.: Visa, Master, Elo) informada pela tokenização na adquirente. | [optional] 
**expiration_month** | **int** | Mês de validade do cartão (1 a 12). Obrigatório ao salvar via provider_card_token. | [optional] 
**expiration_year** | **int** | Ano de validade com 4 dígitos. Obrigatório ao salvar via provider_card_token. | [optional] 
**holder_name** | **str** | Nome impresso no cartão. Obrigatório ao salvar via provider_card_token. | [optional] 
**holder_document** | **str** | CPF ou CNPJ do titular do cartão, somente dígitos. | [optional] 

## Example

```python
from payzu_gateway.models.save_customer_card_request import SaveCustomerCardRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SaveCustomerCardRequest from a JSON string
save_customer_card_request_instance = SaveCustomerCardRequest.from_json(json)
# print the JSON string representation of the object
print(SaveCustomerCardRequest.to_json())

# convert the object into a dict
save_customer_card_request_dict = save_customer_card_request_instance.to_dict()
# create an instance of SaveCustomerCardRequest from a dict
save_customer_card_request_from_dict = SaveCustomerCardRequest.from_dict(save_customer_card_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


