# SearchSubscriptionsRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cursor** | **str** | Cursor da paginação. | [optional] 
**limit** | **int** | Quantidade máxima de itens por página. | [optional] 
**created_from** | **date** | Criados a partir deste dia, no horário de Brasília. | [optional] 
**created_to** | **date** | Criados até este dia, no horário de Brasília. | [optional] 
**status** | **str** | Filtra pelo status. | [optional] 
**customer_id** | **str** | Filtra pelo cliente. | [optional] 
**plan_id** | **str** | Filtra pelo plano. | [optional] 
**code** | **str** | Filtra pelo código da assinatura. | [optional] 
**query** | **str** | Busca textual. | [optional] 
**next_from** | **date** | Próximo ciclo a partir deste dia, no horário de Brasília. | [optional] 
**next_to** | **date** | Próximo ciclo até este dia, no horário de Brasília. | [optional] 

## Example

```python
from payzu_gateway.models.search_subscriptions_request import SearchSubscriptionsRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SearchSubscriptionsRequest from a JSON string
search_subscriptions_request_instance = SearchSubscriptionsRequest.from_json(json)
# print the JSON string representation of the object
print(SearchSubscriptionsRequest.to_json())

# convert the object into a dict
search_subscriptions_request_dict = search_subscriptions_request_instance.to_dict()
# create an instance of SearchSubscriptionsRequest from a dict
search_subscriptions_request_from_dict = SearchSubscriptionsRequest.from_dict(search_subscriptions_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


