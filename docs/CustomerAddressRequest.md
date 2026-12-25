# CustomerAddressRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**street** | **str** | Logradouro. | 
**number** | **str** | Número. | [optional] 
**complement** | **str** | Complemento. | [optional] 
**district** | **str** | Bairro. | 
**city** | **str** | Cidade. | 
**state** | **str** | UF. | 
**zip_code** | **str** | CEP. | 
**country** | **str** | País. | [optional] 
**is_primary** | **bool** | Define como endereço principal. | [optional] 

## Example

```python
from payzu_gateway.models.customer_address_request import CustomerAddressRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CustomerAddressRequest from a JSON string
customer_address_request_instance = CustomerAddressRequest.from_json(json)
# print the JSON string representation of the object
print(CustomerAddressRequest.to_json())

# convert the object into a dict
customer_address_request_dict = customer_address_request_instance.to_dict()
# create an instance of CustomerAddressRequest from a dict
customer_address_request_from_dict = CustomerAddressRequest.from_dict(customer_address_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


