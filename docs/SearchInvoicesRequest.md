# SearchInvoicesRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cursor** | **str** | Cursor da paginação. | [optional] 
**limit** | **int** | Quantidade máxima de itens por página. | [optional] 
**created_from** | **date** | Criados a partir deste dia, no horário de Brasília. | [optional] 
**created_to** | **date** | Criados até este dia, no horário de Brasília. | [optional] 
**status** | **str** | Filtra pelo status da fatura. | [optional] 
**payment_method** | **str** | Faturas com alguma tentativa neste meio de pagamento. | [optional] 
**customer_id** | **str** | Filtra pelo ID do cliente. | [optional] 
**subscription_id** | **str** | Filtra pelo ID da assinatura. | [optional] 
**payment_link_id** | **str** | Filtra pelo ID do link de pagamento. | [optional] 
**external_reference** | **str** | Filtra pela referência externa. | [optional] 
**due_from** | **date** | Vencimento a partir deste dia, no horário de Brasília. | [optional] 
**due_to** | **date** | Vencimento até este dia, no horário de Brasília. | [optional] 
**paid_from** | **date** | Pagas a partir deste dia, no horário de Brasília. | [optional] 
**paid_to** | **date** | Pagas até este dia, no horário de Brasília. | [optional] 
**updated_from** | **date** | Inclua alterações a partir deste dia, no horário de Brasília. | [optional] 
**updated_to** | **date** | Alteradas até este dia, no horário de Brasília. | [optional] 
**query** | **str** | Busca textual livre. | [optional] 

## Example

```python
from payzu_gateway.models.search_invoices_request import SearchInvoicesRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SearchInvoicesRequest from a JSON string
search_invoices_request_instance = SearchInvoicesRequest.from_json(json)
# print the JSON string representation of the object
print(SearchInvoicesRequest.to_json())

# convert the object into a dict
search_invoices_request_dict = search_invoices_request_instance.to_dict()
# create an instance of SearchInvoicesRequest from a dict
search_invoices_request_from_dict = SearchInvoicesRequest.from_dict(search_invoices_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


