# UpdateCustomerAddressRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**street** | **str** | Logradouro. | [optional] 
**number** | **str** | Número. | [optional] 
**complement** | **str** | Complemento. | [optional] 
**district** | **str** | Bairro. | [optional] 
**city** | **str** | Cidade. | [optional] 
**state** | **str** | UF. | [optional] 
**zip_code** | **str** | CEP. | [optional] 
**country** | **str** | País. | [optional] 
**is_primary** | **bool** | Define como endereço principal. | [optional] 

## Example

```python
from payzu_gateway.models.update_customer_address_request import UpdateCustomerAddressRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateCustomerAddressRequest from a JSON string
update_customer_address_request_instance = UpdateCustomerAddressRequest.from_json(json)
# print the JSON string representation of the object
print(UpdateCustomerAddressRequest.to_json())

# convert the object into a dict
update_customer_address_request_dict = update_customer_address_request_instance.to_dict()
# create an instance of UpdateCustomerAddressRequest from a dict
update_customer_address_request_from_dict = UpdateCustomerAddressRequest.from_dict(update_customer_address_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


