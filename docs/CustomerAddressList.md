# CustomerAddressList


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[CustomerAddress]**](CustomerAddress.md) |  | 

## Example

```python
from payzu_gateway.models.customer_address_list import CustomerAddressList

# TODO update the JSON string below
json = "{}"
# create an instance of CustomerAddressList from a JSON string
customer_address_list_instance = CustomerAddressList.from_json(json)
# print the JSON string representation of the object
print(CustomerAddressList.to_json())

# convert the object into a dict
customer_address_list_dict = customer_address_list_instance.to_dict()
# create an instance of CustomerAddressList from a dict
customer_address_list_from_dict = CustomerAddressList.from_dict(customer_address_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


