# UpdateCustomerCardRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**holder_name** | **str** | Nome impresso no cartão. | [optional] 
**holder_document** | **str** | CPF ou CNPJ do titular do cartão. | [optional] 
**expiration_month** | **int** | Mês de validade do cartão. | [optional] 
**expiration_year** | **int** | Ano de validade do cartão. | [optional] 

## Example

```python
from payzu_gateway.models.update_customer_card_request import UpdateCustomerCardRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateCustomerCardRequest from a JSON string
update_customer_card_request_instance = UpdateCustomerCardRequest.from_json(json)
# print the JSON string representation of the object
print(UpdateCustomerCardRequest.to_json())

# convert the object into a dict
update_customer_card_request_dict = update_customer_card_request_instance.to_dict()
# create an instance of UpdateCustomerCardRequest from a dict
update_customer_card_request_from_dict = UpdateCustomerCardRequest.from_dict(update_customer_card_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


