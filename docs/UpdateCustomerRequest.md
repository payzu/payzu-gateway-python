# UpdateCustomerRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Nome completo. | [optional] 
**email** | **str** | E-mail. | [optional] 
**phone** | **str** | Celular que recebe os avisos por SMS. | [optional] 
**birth_date** | **str** | Data de nascimento. | [optional] 
**document** | **str** | CPF ou CNPJ; não muda depois da criação. | [optional] 
**address** | [**UpdateCustomerAddressRequest**](UpdateCustomerAddressRequest.md) | Endereço do cliente; só os campos enviados mudam. | [optional] 
**metadata** | **Dict[str, str]** | Dados adicionais do seu sistema, como o código da filial. | [optional] 
**notifications_disabled** | **bool** | Desliga os avisos ao pagador deste cliente. | [optional] 
**notifications** | [**UpdateCustomerRequestNotifications**](UpdateCustomerRequestNotifications.md) | Avisos ao pagador deste cliente. | [optional] 

## Example

```python
from payzu_gateway.models.update_customer_request import UpdateCustomerRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateCustomerRequest from a JSON string
update_customer_request_instance = UpdateCustomerRequest.from_json(json)
# print the JSON string representation of the object
print(UpdateCustomerRequest.to_json())

# convert the object into a dict
update_customer_request_dict = update_customer_request_instance.to_dict()
# create an instance of UpdateCustomerRequest from a dict
update_customer_request_from_dict = UpdateCustomerRequest.from_dict(update_customer_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


