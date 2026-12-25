# SearchCustomersRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cursor** | **str** | Cursor da paginação. | [optional] 
**limit** | **int** | Quantidade máxima de itens por página. | [optional] 
**created_from** | **date** | Criados a partir deste dia, no horário de Brasília. | [optional] 
**created_to** | **date** | Criados até este dia, no horário de Brasília. | [optional] 
**query** | **str** | Busca no nome, no e-mail e no documento do cliente. | [optional] 
**document** | **str** | Filtra pelo CPF ou CNPJ do cliente. | [optional] 
**email** | **str** | Filtra pelo e-mail do cliente. | [optional] 
**subscription_status** | **str** | Clientes com assinatura neste status. | [optional] 
**plan_id** | **str** | Clientes com assinatura deste plano. | [optional] 

## Example

```python
from payzu_gateway.models.search_customers_request import SearchCustomersRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SearchCustomersRequest from a JSON string
search_customers_request_instance = SearchCustomersRequest.from_json(json)
# print the JSON string representation of the object
print(SearchCustomersRequest.to_json())

# convert the object into a dict
search_customers_request_dict = search_customers_request_instance.to_dict()
# create an instance of SearchCustomersRequest from a dict
search_customers_request_from_dict = SearchCustomersRequest.from_dict(search_customers_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


