# CreateCustomerRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Nome completo. | 
**email** | **str** | E-mail. | 
**phone** | **str** | Celular que recebe os avisos por SMS. | [optional] 
**birth_date** | **str** | Data de nascimento. | [optional] 
**document** | **str** | CPF ou CNPJ, só números. | 
**address** | [**CustomerAddressRequest**](CustomerAddressRequest.md) | Endereço do cliente. | [optional] 
**metadata** | **Dict[str, str]** | Dados adicionais do seu sistema, como o código da filial. | [optional] 

## Example

```python
from payzu_gateway.models.create_customer_request import CreateCustomerRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateCustomerRequest from a JSON string
create_customer_request_instance = CreateCustomerRequest.from_json(json)
# print the JSON string representation of the object
print(CreateCustomerRequest.to_json())

# convert the object into a dict
create_customer_request_dict = create_customer_request_instance.to_dict()
# create an instance of CreateCustomerRequest from a dict
create_customer_request_from_dict = CreateCustomerRequest.from_dict(create_customer_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


