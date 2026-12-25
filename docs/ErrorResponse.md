# ErrorResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status_code** | **int** | Status HTTP. | 
**error** | **str** | Nome do status HTTP, como Bad Request, Unauthorized, Not Found ou Too Many Requests. | 
**message** | **str** | Motivo da falha. | 
**code** | **str** | Código estável do erro (PZ*), quando catalogado. | [optional] 
**request_id** | **str** | Nas respostas 5xx, informe este identificador ao suporte. Ele também aparece no cabeçalho X-Request-Id. | [optional] 
**details** | **object** |  | [optional] 

## Example

```python
from payzu_gateway.models.error_response import ErrorResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ErrorResponse from a JSON string
error_response_instance = ErrorResponse.from_json(json)
# print the JSON string representation of the object
print(ErrorResponse.to_json())

# convert the object into a dict
error_response_dict = error_response_instance.to_dict()
# create an instance of ErrorResponse from a dict
error_response_from_dict = ErrorResponse.from_dict(error_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


