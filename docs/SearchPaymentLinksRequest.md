# SearchPaymentLinksRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cursor** | **str** | Cursor da paginação. | [optional] 
**limit** | **int** | Quantidade máxima de itens por página. | [optional] 
**status** | **str** | Filtra pelo status. | [optional] 
**query** | **str** | Termo de busca por nome ou referência. | [optional] 
**external_reference** | **str** | Filtra pela sua referência do link. | [optional] 

## Example

```python
from payzu_gateway.models.search_payment_links_request import SearchPaymentLinksRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SearchPaymentLinksRequest from a JSON string
search_payment_links_request_instance = SearchPaymentLinksRequest.from_json(json)
# print the JSON string representation of the object
print(SearchPaymentLinksRequest.to_json())

# convert the object into a dict
search_payment_links_request_dict = search_payment_links_request_instance.to_dict()
# create an instance of SearchPaymentLinksRequest from a dict
search_payment_links_request_from_dict = SearchPaymentLinksRequest.from_dict(search_payment_links_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


