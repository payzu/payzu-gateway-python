# CustomerPage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[Customer]**](Customer.md) |  | 
**next_cursor** | **str** |  | 

## Example

```python
from payzu_gateway.models.customer_page import CustomerPage

# TODO update the JSON string below
json = "{}"
# create an instance of CustomerPage from a JSON string
customer_page_instance = CustomerPage.from_json(json)
# print the JSON string representation of the object
print(CustomerPage.to_json())

# convert the object into a dict
customer_page_dict = customer_page_instance.to_dict()
# create an instance of CustomerPage from a dict
customer_page_from_dict = CustomerPage.from_dict(customer_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


