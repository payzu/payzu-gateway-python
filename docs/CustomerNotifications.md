# CustomerNotifications


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** |  | 
**opted_out_at** | **str** |  | 

## Example

```python
from payzu_gateway.models.customer_notifications import CustomerNotifications

# TODO update the JSON string below
json = "{}"
# create an instance of CustomerNotifications from a JSON string
customer_notifications_instance = CustomerNotifications.from_json(json)
# print the JSON string representation of the object
print(CustomerNotifications.to_json())

# convert the object into a dict
customer_notifications_dict = customer_notifications_instance.to_dict()
# create an instance of CustomerNotifications from a dict
customer_notifications_from_dict = CustomerNotifications.from_dict(customer_notifications_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


